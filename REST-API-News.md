# 📰 REST API: News

The usage guide for the **News module** of the [REST API](REST-API) (26 Dec 2026): list and search stories, read one with its blocks and audience, write a draft (from a template or not), change it, publish and withdraw it, see who has read and confirmed it, add pictures, and read the topics and templates. Mirrors the interactive documentation at **System → API → Documentation**.

> [!NOTE]
> New to the API? The basics table on **[REST API: Tickets](REST-API-Tickets)** covers base URL, authentication, the response envelope, error codes, rate limits and PATCH semantics - identical across all modules.

**What's distinctive about News:**

| | |
|---|---|
| 🧭 **The screens' own rules** | Every call goes through `NewsService`, the code behind the News screens: each block cleaned to its shape (text through the HTML sanitiser, links http(s) or mailto), a picture only from its own story, a published story changed only by someone allowed to publish, withdraw before delete - and the [workflow triggers](News#everywhere-else) and the writer's notification fire exactly as on screen. |
| 🚀 **Publishing is its own permission** | `news.publish` (publish and withdraw) is separate from `news.create` / `news.update`, so a key made to draft stories can never put one live. |
| 👤 **A key can do no more than its person** | Its analyst also needs **Write news stories** to write and **Publish news** to publish, withdraw or change a published story. Otherwise **403 forbidden**. |
| 🏢 **Narrowed by company** | A key sees the stories for everyone and those aimed at its companies (its analyst's, narrowed by the key's own list). A story aimed only elsewhere is a **404** on every by-id route. A key limited to some companies may aim a story only at them - not at everyone. |
| 🧱 **Blocks, never HTML** | A story's body is a list of `{type, content}` blocks: headline, text, facts, steps, quote, cta, event, people, gallery, items. |
| ⏰ **UTC** | `publish_at` and `expire_at` go in and come out as UTC (`...Z`). |

Give a key the **News** permissions under **System → API**.

---

## 🚀 Quick start

```bash
B="https://your-server/api/v1"; K="Authorization: Bearer fitsm_…"

# What is live now
curl -s -H "$K" "$B/news/stories?state=live" | jq '.data[] | {id, title, reads, confirmed}'

# Write a draft from the Planned maintenance template, then publish it to go live at 06:00 UTC tomorrow
T=$(curl -s -H "$K" "$B/news/templates" | jq '.data[] | select(.builtin_key=="maintenance") | .id')
ID=$(curl -s -H "$K" -H "Content-Type: application/json" -X POST "$B/news/stories" \
     -d "{\"title\":\"Email upgrade on Saturday\",\"template_id\":$T,\"publish_at\":\"2027-01-09T06:00:00Z\"}" | jq '.data.id')
curl -s -H "$K" -X POST "$B/news/stories/$ID/publish" | jq '.data.state'     # "scheduled"

# Who still has to confirm the policy
curl -s -H "$K" "$B/news/stories/42/reads" | jq '{audience, confirmed, waiting_count, waiting: [.waiting[].email]}'
```

## The endpoints

| Method | Path | Permission | What |
|---|---|---|---|
| GET | `/news/stories` | `news.read` | List: `q` (title or summary), `state` (draft, scheduled, live, expired, withdrawn), `topic_id`, `page`, `per_page`. Pinned first, then newest |
| POST | `/news/stories` | `news.create` | A draft. `title` required; `template_id` starts from a template (its blocks, pinned, asks for confirmation - unless you send your own) |
| GET | `/news/stories/{id}` | `news.read` | One story with `blocks`, `audience` (`companies`, `groups`, `people` it reaches), `template_id`, `can_edit`, `can_publish` |
| PATCH | `/news/stories/{id}` | `news.update` | Changes only what you send. `blocks` replaces them all. `template_id` cannot change |
| DELETE | `/news/stories/{id}` | `news.delete` | A draft or withdrawn story, with its pictures. A published one is **409** - withdraw it first |
| POST | `/news/stories/{id}/publish` | `news.publish` | Live now, or scheduled when `publish_at` is in the future. Needs at least one block. With no `expire_at`, the Settings default applies (or the day after its event, for a template that says so) |
| POST | `/news/stories/{id}/withdraw` | `news.publish` | Down at once; keeps its reads; can be published again. Not published: **409** |
| GET | `/news/stories/{id}/reads` | `news.read` | `audience`, `reads`, `confirmed`, `waiting_count`, `read` (who and when), `waiting` (who has not confirmed, when it asks). `limit` names per list (default 200) |
| POST | `/news/stories/{id}/images` | `news.update` | multipart, a file part named `image` (PNG, JPEG, GIF, WebP; 5 MB; never SVG). Returns its `id` |
| GET | `/news/stories/{id}/images/{image_id}/content` | `news.read` | The picture - only one of this story's |
| GET | `/news/topics` | `news.read` | The topics, with colours |
| GET | `/news/templates` | `news.read` | The templates, with their block types and options |
| GET | `/news/templates/{id}` | `news.read` | One, with its blocks |

**Writable fields** (POST and PATCH): `title`, `summary`, `topic_id`, `blocks`, `is_everyone`, `companies` [ids], `groups` [ids], `is_pinned`, `confirm_required`, `confirm_by` (YYYY-MM-DD), `publish_at`, `expire_at`.

## A picture in a story

Upload it to the story, then put its id in a block:

```bash
IMG=$(curl -s -H "$K" -F "image=@banner.jpg" "$B/news/stories/$ID/images" | jq '.data.id')
curl -s -H "$K" -H "Content-Type: application/json" -X PATCH "$B/news/stories/$ID" -d "{\"blocks\":[
  {\"type\":\"headline\",\"content\":{\"image_id\":$IMG,\"style\":\"image\",\"palette\":\"ocean\"}},
  {\"type\":\"text\",\"content\":{\"html\":\"<p>The upgrade takes <strong>two hours</strong>.</p>\"}}]}"
```

A block that names a picture from another story is refused (**422**) - a picture belongs to its story, and is only ever served to someone who may see that story.

## Errors

| Code | When |
|---|---|
| 400 `invalid_parameter` | `state` is not one of the listed values |
| 403 `forbidden` | the key lacks the permission, its analyst lacks Write / Publish, or the audience reaches companies outside the key's |
| 404 `not_found` | no such story, or aimed only at companies outside the key's |
| 409 `conflict` | deleting a published story; withdrawing one that is not published |
| 422 `invalid_field` / `missing_field` | a field is missing or not valid - the message says which |
| 503 `not_ready` | Database Verification has not added the News tables yet |

## Related

- [News](News) · [News - Developer Guide](News-Developer-Guide) (section 9: the REST API) · [REST API](REST-API)
