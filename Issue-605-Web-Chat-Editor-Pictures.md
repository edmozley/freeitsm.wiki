# #605 follow-up: pictures added in the article editor never reached the web chat

*Reported 23 Dec 2026 by @acelr22 on [#605](https://github.com/edmozley/freeitsm/issues/605). Fixed after 7.5.0. Module: Web chat (Knowledge pictures).*

## What you saw

With **Show pictures from the articles in answers** switched on, the web chat AI still said an article had no pictures - even for a public article full of screenshots. The same happened with PNG, JPEG and GIF.

## What was wrong

A Knowledge article can hold a picture in two ways:

| Kind | How it looks in the article | Made by |
|---|---|---|
| **Embedded** | `<img src="data:image/png;base64,...">` - the picture is inside the article | **Every way of adding a picture in the editor**: the Upload tab, paste, drag and drop, and Insert picture from Files (`knowledge.js` `kbEmbedImage()`) |
| **Stored** | `<img src=".../api/knowledge/image.php?id=12">` - a `knowledge_images` row | Only the REST API (`POST /knowledge/articles/{id}/images`) |

The 7.4.0 code looked only for the **stored** kind. On a real install almost every picture is embedded (a read-only check of one install: 2 articles with pictures, both embedded, no stored pictures at all), so the AI was never told about any picture and said there were none. The tests passed because they made their pictures through the REST API - the one route people using the editor never take.

Files attached to an article as **documents** (PDF, or a picture uploaded as a document) were never part of this feature - only pictures in the article's text.

## The fix

Embedded pictures are now found, offered, remembered and served too.

- **Offered.** Each picture gets a reference: `12` for a stored one (as before), `e<article id>-<sha1 of its base64>` for an embedded one. The AI no longer sees either - it sees `[picture 1: ...]`, `[picture 2: ...]` for this answer (`webchatNumberPictures()`), and FreeITSM swaps the number for the reference when it keeps the picture.

```php
function webchatPictureRef(string $tag, int $articleId): ?string
{
    if (preg_match('~\bsrc\s*=\s*["\']?[^"\'\s>]*api/knowledge/image\.php\?id=(\d{1,10})~i', $tag, $m)) {
        return (string)(int)$m[1];
    }
    $embedded = webchatEmbeddedFromTag($tag);
    return $embedded ? 'e' . $articleId . '-' . $embedded['hash'] : null;
}
```

- **Only real pictures.** PNG, JPEG, GIF or WebP, base64, and the first bytes must be that format's signature - an SVG or a "PNG" that is not one is never offered:

```php
function webchatEmbeddedFromTag(string $tag): ?array
{
    if (!preg_match('~\bsrc\s*+=\s*+["\']?\s*+data:(image/[a-z0-9.+-]++)\s*+;\s*+base64\s*+,([A-Za-z0-9+/=]++)~i', $tag, $m)) {
        return null;
    }
    $type = strtolower($m[1]);
    if (!isset(WEBCHAT_EMBEDDED_TYPES[$type])) return null;
    $head = (string)base64_decode(substr($m[2], 0, 16));
    $signature = [IMAGETYPE_PNG => "\x89PNG", IMAGETYPE_JPEG => "\xFF\xD8\xFF", IMAGETYPE_GIF => 'GIF8', IMAGETYPE_WEBP => 'RIFF'][WEBCHAT_EMBEDDED_TYPES[$type]];
    if (strncmp($head, $signature, strlen($signature)) !== 0) return null;
    if ($signature === 'RIFF' && substr($head, 8, 4) !== 'WEBP') return null;
    return ['type' => $type, 'base64' => $m[2], 'hash' => sha1($m[2])];
}
```

- **Served from the article as it is now.** `api/webchat/image.php` checks the token, that this conversation was shown this picture (new table `webchat_answer_embedded_images`), that a web chat visitor may still read the article (live, public, the widget's company), and then decodes it from the current article - a picture since removed, or bytes that are not the format they claim, is the same plain 404:

```php
function webchatEmbeddedPicture(PDO $conn, int $articleId, string $hash): ?array
{
    $st = $conn->prepare('SELECT body FROM knowledge_articles WHERE id = ?');
    $st->execute([$articleId]);
    $body = (string)$st->fetchColumn();
    if ($body === '' || !preg_match_all('~<img\b[^>]*+>~i', $body, $tags)) return null;
    foreach ($tags[0] as $tag) {
        $e = webchatEmbeddedFromTag($tag);
        if (!$e || !hash_equals($e['hash'], $hash)) continue;
        $bytes = base64_decode($e['base64'], true);
        if ($bytes === false || $bytes === '') return null;
        $info = @getimagesizefromstring($bytes);
        if (!$info || $info[2] !== WEBCHAT_EMBEDDED_TYPES[$e['type']]) return null;
        return ['mime' => image_type_to_mime_type($info[2]), 'bytes' => $bytes];
    }
    return null;
}
```

- **The widget** accepts both reference shapes in `![description](picture:REF)` and posts the reference as a string.

> ⚠️ **TRAP** (now a `TRAP:` comment in `webchatPictureRef()`): the `[^"'\s>]*` before `api/knowledge` must not be possessive (`*+`) - it swallows the address and never gives it back, so no stored picture matches. I made exactly that slip while adding the possessive patterns for the long base64; the test caught it.

## Files

| File | Change |
|---|---|
| 🔴 `includes/webchat/images.php` | Embedded pictures: `webchatPictureRef()`, `webchatEmbeddedFromTag()`, `webchatNumberPictures()`, `webchatEmbeddedPicture()`, `webchatConversationMayViewEmbedded()`; references instead of image ids |
| 🔴 `api/webchat/image.php` | Serves either kind |
| 🟡 `includes/webchat/ai.php` | The AI gets numbers 1, 2, 3 |
| 🟡 `api/webchat/widget.js` | Both reference shapes |
| 🟢 `database/freeitsm.sql`, `includes/db_verify_schema.php`, `includes/db_verify_indexes.php` | New table `webchat_answer_embedded_images` |
| 🟢 `tests/webchat-article-images.php` | 18 -> 33 checks |

## How it was proved

- `tests/webchat-article-images.php` (33 checks) now embeds **real** PNG, JPEG, GIF and WebP pictures exactly as the editor does, plus an SVG and a fake PNG: all four are offered and served byte for byte to their chat; the SVG and the fake are never offered; another chat, the same picture named under another article, the article made internal, and a picture since taken out of the article are all 404. End to end through `send.php` with the stand-in model, the answer keeps the embedded picture and the chat can fetch it.
- **A real run** on a test install: an article written in the **real editor in Chrome** with four real screenshots (PNG, JPEG, GIF, WebP) put in through the editor's own picture handler, saved as public; a widget with pictures on; and the **real AI** (OpenRouter, Llama 4 Maverick). Asked how to log a ticket and for a picture of the inbox, it showed two of the article's pictures, the visitor could enlarge them, and the ticket said `[picture: ...]` in their place. The AI was sent 482 tokens - the pictures themselves never go to the AI, only their markers.

![The article in the real editor, with embedded pictures](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/605-fix-editor.png)

![The real AI's answer with two pictures from the article](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/605-fix-real-chat.png)

![A picture enlarged](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/605-fix-enlarged.png)

## What this means for you

After the next release, pictures you add to a **public** article in the editor - uploaded, pasted, dragged in or inserted from Files - can be shown in web chat answers, once **Show pictures from the articles in answers** is on for the widget (Tickets -> Settings -> Web chat -> edit the widget, AI section). Nothing to redo in your articles.

## Related

- [Web Chat](Web-Chat#pictures-from-the-articles-740-605) - the setting
- [Web Chat developer guide - pictures from the articles](Web-Chat-Developer-Guide#pictures-from-the-articles-605)
- [Code traps](Code-Traps)
