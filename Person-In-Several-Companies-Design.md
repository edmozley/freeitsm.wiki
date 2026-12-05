# A person who raises requests for several companies - Design

**Status: BUILT** after 5.19.0 (agreed by Ed, 5 December 2026). User side: [One company supporting another - One person raising requests for several companies](One-Company-Supporting-Another#one-person-raising-requests-for-several-companies-after-5190-398); code: [Company support links - Developer Guide](Company-Support-Links-Developer-Guide#one-person-raising-for-several-companies-after-5190-398). Raised in [#398](https://github.com/edmozley/freeitsm/issues/398) by @pappas81: one person raises and pays for requests for nine satellite companies.

## Decided

| Date | Decision | Who |
|---|---|---|
| 2026-12-05 | **A home company, plus "may also act for"**: a person keeps one company and gets a list of other companies they may raise requests for. In the portal and on a new ticket they choose which company the request is for (defaulting to their own). **Each ticket stays in exactly one company**, so access, reporting, SLAs and company-scoped analysts work unchanged. | Ed |
| 2026-12-05 | **Not** full many-to-many membership (a person equally in several companies) - it would change the portal's "my tickets", company-scoped analysts, reports and every company filter | Ed |
| 2026-12-05 | **Not** "keep as today" (analysts moving tickets by hand) | Ed |

Closest to ITIL (service request management): the *user* raising a request and the *customer* it is for are separate - the customer is chosen per request.

## Worked out while building (5 December 2026)

| Question | Answer |
|---|---|
| Where the list is edited | The person editor (People and Tickets -> Users) - *May also raise requests for*, only companies the analyst can reach; the REST API as `acts_for` on `/users/{id}` |
| Together or by company on the portal | **Together**: *My tickets* already lists every ticket the person raised, whatever its company - no change needed |
| "Only these people may raise requests for us" | **The list is that permission**: a company receives portal requests only from its own people and people with it on their list. No extra setting |
| Their manager's Team tickets | Unchanged: the manager's company and its supporters (#228). A ticket raised for another company is that company's |
