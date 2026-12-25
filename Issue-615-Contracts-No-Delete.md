# #615 - There was no way to delete a contract

**Reported:** December 2026 by @acelr22 ([#615](https://github.com/edmozley/freeitsm/issues/615)) · **Module:** Contracts · **Fixed:** after 7.7.0, in the next release

## What you saw

A contract added by mistake, or a test one, could not be removed. The contract page had Back, Task, Calendar, Equipment report and Edit - and nothing else. The list had no delete either.

| Before (the report) | After |
|---|---|
| ![The contract page with no Delete](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/615-before.gif) | ![Delete beside Edit](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/615-after.png) |

## What was wrong

The delete itself had been written long ago: `api/contracts/delete_contract.php` calls `ContractsService::deleteContract()`, which removes the contract, its terms, its earlier terms and its equipment links in one transaction, clears the link on tasks, calendar events, RFPs and software licences, takes the contract out of search and fires the `contract.deleted` workflow trigger. The REST API (`DELETE /api/v1/contracts/{id}`) used it too.

**No screen called it.** The button was simply never put on the page - so only the API could delete a contract.

## Two more gaps found on the way

Putting a button on the page means people will now use the delete, so I read it again end to end:

- **Purchase orders kept pointing at the deleted contract.** `purchase_orders.contract_id` has no foreign key (Database Verification adds columns, not keys), and the delete did not clear it. A purchase order raised against the contract would have shown a link to nothing.
- **Documents kept their link.** Documents attached to the contract stayed in the library (correct) but still named the deleted contract as their parent.

## The fix

The service (`includes/services/contracts.php`):

```php
// #615: purchase_orders too - its contract_id has no foreign key, so a deleted contract
// would leave a purchase order pointing at nothing.
foreach (['tasks', 'calendar_events', 'rfps', 'software_licences', 'purchase_orders'] as $t) {
    try {
        $conn->prepare("UPDATE `$t` SET contract_id = NULL WHERE contract_id = ?")->execute([$id]);
    } catch (Exception) { /* table absent on a minimal install */ }
}
...
// #615: its documents stay in the document library - only their link to this contract goes.
require_once __DIR__ . '/../documents.php';
documentsDetachParent($conn, 'contract', $id);
```

`documentsDetachParent()` is the shared helper every module's delete path uses, so documents behave the same here as everywhere else.

The page (`contracts/view.php`) gets an outlined **Delete** beside Edit - outlined so it never reads as the main action - and a confirmation that says exactly what goes and what stays:

```javascript
async function deleteContract() {
    const okToGo = typeof window.showConfirm === 'function'
        ? await window.showConfirm({
              title: window.t('contracts.detail.delete_title'),
              message: window.t('contracts.detail.delete_message'),
              okLabel: window.t('contracts.actions.delete'), okClass: 'danger'
          })
        : confirm(window.t('contracts.detail.delete_message'));
    if (!okToGo) return;
    // POST delete_contract.php {id}, then back to the list
}
```

The dialog reads: *"This deletes the contract, its terms, its earlier terms and its equipment links for good. Tasks, calendar events, purchase orders, domains, projects and documents linked to it are kept and simply lose the link. It cannot be undone - to keep its history, give it an inactive status instead."*

## Files

| | File | What changed |
|---|---|---|
| 🔴 | `includes/services/contracts.php` | `deleteContract()` clears `purchase_orders.contract_id` and detaches documents |
| 🟡 | `contracts/view.php` | Delete button, its style and `deleteContract()` |
| 🟢 | `lang/en/contracts.php`, `contracts/help.php` | Button, dialog and error words; a "Deleting a contract" help paragraph |
| 🟢 | `tests/contract-delete.php` | New test |

## How it was proved

`tests/contract-delete.php` (7 checks) makes a ZZ contract with a purchase order and a document linked to it, checks the contract page now carries the Delete button, deletes it through the real `delete_contract.php` endpoint, and checks the contract is gone, the purchase order and document still exist and neither points at it any more. On the old code 3 checks fail (no button, the purchase order still linked, the document still linked); on the new code all 7 pass. Every other Contracts suite still passes (notice 59, value decimals 11, MCP tools 17, assets 24, description lines 5, documents API 26, data protection 20).

## What this means for you

Open a contract and press **Delete**. Use it for mistakes and test contracts. For a contract that has simply ended, give it an inactive status instead - that keeps its history, its terms and its notes.

Deleting needs nothing beyond access to Contracts: the module has no read-only level today, so anyone who can edit a contract can delete it, as through the API before.

## Related

- [Contracts](Contracts) · [Linking equipment to contracts - developer guide](Linking-Equipment-to-Contracts-Developer-Guide) · [Cloud applications and renewals - developer guide](Cloud-Applications-and-Renewals-Developer-Guide) (the software licences TRAP)
- [Bugs resolved](Bugs-Resolved)
