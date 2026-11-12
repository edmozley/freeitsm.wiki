# 📒 Chart of accounts — Developer Guide

**Since 5.1.0 · [#282](https://github.com/edmozley/freeitsm/issues/282) slice 1 of 5 · User guide: [Chart of accounts](Chart-of-Accounts) · API: [REST API: Chart of accounts](REST-API-Accounts) · Design: [Projects: a chart of accounts](Project-Chart-Of-Accounts-Design)**

---

## 🔑 The one-line version

**It is [Cost centres](Cost-Centres-Developer-Guide) with a `kind` column.** Every file was made from its cost-centre twin on purpose, so the two lists behave identically for the finance people who keep them - same code rules, same import, same sync, same REST shape. Read the cost-centre guide for the shared rules; this page covers what is different.

## 📁 Files

| | File | Twin of |
|---|---|---|
| ⚙️ | `includes/services/accounts.php` - `AccountsService` | `includes/services/cost_centres.php` |
| 🔌 | `api/system/accounts.php` - the screen's endpoint (list, save, delete, import preview/apply, export) | `api/system/cost_centres.php` |
| 🔌 | `api/v1/resources/accounts.php` - REST `/accounts` + `/accounts/sync` | `api/v1/resources/cost_centres.php` |
| 🖥️ | `system/accounts/index.php` | `system/cost-centres/index.php` (classes `ac-` for `cc-`) |
| 📄 | `system/help/accounts.php` + its `_registry.php` entry | `system/help/cost-centres.php` |
| 🗄️ | `accounts` in `database/freeitsm.sql`, `includes/db_verify_schema.php`, `db_verify_indexes.php` (`uq_accounts_code`, `ix_accounts_parent`), `api/system/db_verify.php` (`fk_accounts_parent` SET NULL, `fk_accounts_tenant` CASCADE), `db_verify_modules.php` | `cost_centres` |
| 🧩 | `system/includes/areas.php` (tile + ledger icon), `lang/en/system.php` (`system.accounts.*`, `system.landing.accounts_*`), Feature Bingo `system.accounts` | |
| 🔌 | `api/v1/lib/routes.php`, `permissions.php` (`accounts`: read/create/update/delete), `modules.php` (`system`), `index.php`, `openapi_schemas.php` (`Account`, `AccountSyncResult`) | |
| ✅ | `tests/accounts.php` (36, rolled back), `tests/accounts-http.php` (25, the real endpoints + the page in Chrome) | `tests/cost-centres.php` |

## The table

```sql
CREATE TABLE accounts (
    id INT AUTO_INCREMENT, tenant_id INT NOT NULL,
    code VARCHAR(50) NOT NULL,            -- TEXT: "2.0.3.0.4", "0010"
    name VARCHAR(150) NOT NULL,
    kind VARCHAR(20) NOT NULL DEFAULT 'expense',   -- expense | fixed_asset | payroll | income
    description VARCHAR(500) NULL, parent_id INT NULL,
    is_active TINYINT(1) NOT NULL DEFAULT 1, created_datetime, updated_datetime, is_demo,
    UNIQUE KEY uq_accounts_code (tenant_id, code)   -- unicode_ci: ignores case
);
```

## 🔑 `kind`

- **`AccountsService::KINDS`** = `['expense', 'fixed_asset', 'payroll', 'income']`, in the order the breakdown will show them (slice 5). Stored as these keys.
- **`cleanKind()`** maps words onto keys - *Fixed asset*, *Capex*, *Salaries*, *Revenue*, *Anlagevermögen*, *Erlöse*... - lower-cased with everything but `a-z` removed, so the import takes a finance system's own words. An unknown word is `invalid_field`; blank is `missing_field`.
- **Required on create** (screen, `POST /accounts`). It can be changed, never emptied.
- **In `sync()`**: a *new* code with no kind takes the **nearest ancestor's** kind in the *finished* list - a parent earlier or later in the same file, or one already there. With no ancestor that has one, the row is an error (*"needs a kind ... or a parent to take one from"*), and the whole sync writes nothing, as for every error. A blank kind on an *existing* code leaves it as it is.
- **On screen**, choosing a parent for a *new* account sets the Kind box to the parent's kind.

## Traps

- **`openapi_schemas.php` has hand-written comments** - the schemas were added by text insertion (copying the `CostCentre` blocks), never by round-tripping through `var_export`. Same rule as cost centres.
- **Delete has no usage check yet.** `AccountsService::delete()` refuses only while an account has children. When budget lines and tasks start naming accounts (slices 2-3), add a usage check there as `CostCentresService::delete()` has - a TRAP comment marks the spot.
- **Keep the twins in step.** A fix to the cost-centre import, sync or code rules almost certainly belongs in the accounts copy too, and the other way round.

## What is next

Slices 2-5 ([the design](Project-Chart-Of-Accounts-Design#build-order-each-a-release-of-its-own)): accounts and splits on budget lines with project defaults; percentage splits on tasks, with a dated split history so the **Projects → Settings → Budget** setting *re-split all hours / only hours from then on* can be honoured; income lines; the By-account view per project and across projects, Report Packs block, export, API and AI briefing.

---

**See also:** [Cost centres — Developer Guide](Cost-Centres-Developer-Guide) · [REST API: Chart of accounts](REST-API-Accounts)
