# QR asset labels

Stick a code on a laptop, scan it with a phone, and you're looking at the asset — with its history, its owner, and the ability to change its status and location while you're stood next to it.

The point isn't the QR code. It's that walking round with a phone becomes a way of *doing* the asset audit instead of writing it on a pad and typing it up afterwards.

---

## The two halves

**Printing** — FreeITSM gives each asset a number and a code, and you print them onto label stock.

**Scanning** — anyone with access scans a label and lands on that asset.

And a third path for companies that don't want FreeITSM picking the numbers: see [Using pre-printed tags](#using-pre-printed-tags).

## Asset tags

An **asset tag** is the number you write on kit — *LT0001*, *DT0042*. Open any asset and it's the first field on **Key info**.

**Tags are unique per company.** Two companies on one install can each run their own LT0001 without colliding; only the QR itself is unique across the whole install. If you type a tag that's already in use, FreeITSM tells you **which asset has it** rather than just refusing — so you can go and look rather than hunt through a list.

Tags are optional. An asset without one still gets a working QR label; the label just prints *no tag* where the number would be.

### Automatic tags

Switch on **Assets → Settings → Asset tags** and every new asset gets the next tag in sequence — whether it's added by hand, through the API, from an import, by the inventory agent or by Intune. You choose the shape in one line, with the same tokens as ticket numbering: `AST-{#####}`, `{COMPANY}-LT-{####}`, `IT{YY}-{######}`. The screen shows the next few tags as you type.

- A tag typed in by hand is always kept.
- Each company counts on its own unless you choose to count once across them all.
- **A number is never given out twice** — not after the asset is deleted, and not if you move the counter. You can move it forward, never back.
- A tag can still be changed on the asset; the change is in its history, and the label's QR keeps working, because it never contained the tag.

It's off until you switch it on.

## Printing labels

**One asset:** open it and click **Print label**.

**A batch:** in the asset list, **Ctrl+click** or **Shift+click** to pick several — exactly as you'd select files — then **Print labels** on the bar that appears. A plain click still just opens an asset, so nothing changes if you never use it.

Either way you get a print sheet:

- Pick your **label stock** — 65, 40, 24 or 12 labels per A4 sheet.
- Each label carries the **QR and the asset tag**, plus the fields you choose under **Assets → Settings → Asset labels & QR** — hostname, serial, model, location, a finance ID from your custom fields — in the order you choose, with an optional header, footer and your logo in the middle of the QR. The tag is printed as text as well as encoded, because a scuffed or dirty code still has to be readable by a person — which is why asset tags survived the invention of the barcode.
- **Print** goes through your browser's normal print dialog. There's no PDF step and nothing to install.

> **Check the alignment on plain paper first.** Printers vary by a millimetre or two, and label stock is expensive to waste. The dashed guides you see on screen don't print.

The codes are generated **inside your own install** — nothing about your estate is sent to an outside QR service.

## Scanning a label

Point any phone camera at the code. No app.

You'll land on a page built for a phone, showing what the thing is, who has it, its serial, warranty and when it was last seen — and letting you **change its status and location** on the spot. Anything heavier links through to the full record.

**You need to be signed in.** If you're not, the page says so; sign in and scan again. The label is in your hand, so that's the shortest way back.

**A label for a company you can't access simply isn't recognised** — the same answer you'd get from a code that doesn't exist, so a label can't be used to find out what exists elsewhere on the install.

## Scanning a lot of labels — the built-in scanner

The phone camera above is the easiest way to look **one** thing up. It's the wrong tool for a stocktake: updating forty assets means leaving FreeITSM, opening the camera, tapping the banner, editing, and repeating the whole dance forty times.

**Assets → Scan** keeps the camera on screen, so the loop is scan, done, scan again. Two modes, because what a scan should *mean* depends on the job:

| Mode | What a scan does |
| --- | --- |
| **Look up** | Opens that asset. The single-asset case. |
| **Stocktake** | Choose a status and/or location **once, up front**; then every asset you scan is updated as you go, with a running count and a list of what you've done. |

Things worth knowing:

- **An asset already set the way you're setting it is counted as seen and left alone.** A stocktake shouldn't fill five hundred asset histories with changes that changed nothing.
- **Resting the camera on one label doesn't count it five times.** Each asset counts once per session, so the number at the top is one you can trust.
- **Undo last** puts the most recent one back, for the inevitable wrong laptop.
- It reads **FreeITSM's own labels and the manufacturer's barcode** already on most kit — so an asset you haven't tagged yet is still findable by its serial.
- You can **type** a tag, serial or hostname when a label is damaged or the camera is blocked.
- A **torch** toggle appears on phones that expose it, which matters on a dim shelf.
- A scan gives a short **buzz and blip**, because in a store room you're looking at the kit, not the screen.
- Decoding happens **entirely on your phone**. No image goes anywhere.

> ⚠️ **The camera needs an `https` address.** Browsers refuse camera access on a plain `http://` one — a browser rule, not a FreeITSM one. There the page says so and typing still works. It's the same address the labels point at, so if your labels work, the scanner will.

Every edit made this way goes through the **same code path as a desktop edit**, so asset history and the warranty calendar are updated exactly as they always were. A phone edit is not a lesser edit.

## Using a professional printing company

Durable labels — polyester or anodised aluminium — outlast anything you'll print in the office, and matter far more than the encoding once a laptop has been knocked about for three years.

There's no single standard for asset labels, but there is a standard *process*, and FreeITSM produces what it needs:

1. Select your assets and open the print sheet.
2. Click **CSV for a printer**. You get one row per label — asset tag, hostname, serial, and the QR's URL as plain text.
3. Send that to the print house. They'll merge it into their own template (the trade calls this **variable data printing**) and send you a proof.

The QR contains an ordinary web address, which every print system can encode and every phone can read — so you're not asking them to do anything unusual.

## Using pre-printed tags

Plenty of companies buy a box of sequentially numbered tags rather than printing their own. Then the job is the other way round: the sticker exists, and the database needs to agree with it.

**Assets → Assign tags** is built for that, and for doing it quickly:

1. **Scan the asset** — point a barcode scanner at the manufacturer's serial sticker, which is already on virtually every piece of kit. (You can type a hostname or an existing tag instead.)
2. Check the asset it found — it's shown before you go any further.
3. **Scan or type the tag** going on it, and save. It resets straight to step 1 for the next one.

A barcode scanner is just a keyboard that types and presses Enter, so there's nothing to install or pair. A running list of what you've tagged builds up as you go, and a tag that's already in use is refused **without losing your place**, so you can put a different one on and carry on.

Matching is **exact** — no near-misses — because the one genuinely bad outcome here is putting a tag on the wrong machine.

## Good to know

- **Codes are minted when you first print**, not when the asset is created. An install with 4,000 auto-discovered machines isn't carrying 4,000 codes for labels nobody will print.
- **A tag change is recorded** in the asset's history, like any other field.
- **Re-printing gives the same code.** A label that's fallen off can be replaced without invalidating anything.
- **Company scoping applies throughout** — the list you print from, the CSV, and the scan itself.

## See also

- [Assets](Assets) — the module this lives in
- [QR asset labels — Developer Guide](Asset-QR-Labels-Developer-Guide) — how labels are made, under the hood
- [Asset scanning — Developer Guide](Asset-Scanning-Developer-Guide) — how a scan is read, under the hood
- [Multi-Tenancy](Multi-Tenancy) — why tags are per-company
- [Database Verification](Database-Integrity) — needed once after upgrading, before labels work
