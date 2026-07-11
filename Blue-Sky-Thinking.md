# Blue sky thinking

A holding area for ideas that have been **explored and written up, but are *not* committed to being built**.

Everything here has had real thought put into it — enough to understand the shape, the upside, and the catch. What lands a page in this section rather than on a roadmap is that the honest answer to *"should we build this?"* is currently **"not yet, maybe never"** — usually for one of:

- **Risk management** — the feature opens a security or data‑integrity hole serious enough that it only ships if mitigated to a very high standard (and might reasonably never clear that bar).
- **Complexity vs reward** — the payoff is real but modest, and the cost/maintenance/edge‑cases outweigh it for now.
- **Uncertain demand** — a neat idea looking for enough of a need to justify it.

> **Being here is not a rejection.** These pages exist so the thinking isn't lost: if an idea is revived later, the analysis (and the reasons for caution) are already on record rather than re‑derived from scratch. Equally, an idea staying parked **indefinitely** is a perfectly acceptable outcome.

---

## Parked ideas

- **[Remote Image Archiving](Remote-Image-Archiving)** — download remote (`https://`) email images into FreeITSM at import, for archival integrity, anti‑tracking privacy and offline rendering. Genuinely useful, but the naive form is a **Server‑Side Request Forgery** risk (the server fetching attacker‑supplied URLs from inside the firewall). Ships only with a fully hardened safe‑fetch helper — may never.
- **[Content Security Policy hardening](Content-Security-Policy-Hardening)** — making FreeITSM run under a *strict* CSP (no inline script). A legitimate defence‑in‑depth goal, but the app (like most server‑rendered PHP) relies on ~1,300 inline handlers and 159 inline script blocks, so full strict‑CSP is a large, phased, per‑module refactor — not a bug fix. A working `'unsafe-inline'` policy is documented for today. Raised in [#43](https://github.com/edmozley/freeitsm/issues/43).

---

*New parked ideas get their own page and a line here. Keep each page honest about the catch, not just the upside.*
