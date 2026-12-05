# A person who raises requests for several companies - Design

**Status: AGREED** (Ed, 5 December 2026) - to build. Raised in [#398](https://github.com/edmozley/freeitsm/issues/398) by @pappas81: one person raises and pays for requests for nine satellite companies.

## Decided

| Date | Decision | Who |
|---|---|---|
| 2026-12-05 | **A home company, plus "may also act for"**: a person keeps one company and gets a list of other companies they may raise requests for. In the portal and on a new ticket they choose which company the request is for (defaulting to their own). **Each ticket stays in exactly one company**, so access, reporting, SLAs and company-scoped analysts work unchanged. | Ed |
| 2026-12-05 | **Not** full many-to-many membership (a person equally in several companies) - it would change the portal's "my tickets", company-scoped analysts, reports and every company filter | Ed |
| 2026-12-05 | **Not** "keep as today" (analysts moving tickets by hand) | Ed |

Closest to ITIL (service request management): the *user* raising a request and the *customer* it is for are separate - the customer is chosen per request.

## To work out while building

- Where the list is edited (the person's page in People, and the REST API).
- Whether the portal shows a person's requests for all their companies together, or by company.
- Whether a company may say "only these people may raise requests for us".
