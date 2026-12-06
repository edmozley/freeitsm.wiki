# Security: People pages listed tickets from other departments

**Fixed in 6.0.3 · Found while building AI tools for People · Present in 5.1.0 to 6.0.2 · Module: People**

---

## Timeline

| Date | What happened |
|---|---|
| 6 December 2026 | **Found** while building `person_summary`, the People tool of the [MCP expansion](MCP-Expansion-Design), which reads a person through the People page's own functions. |
| 6 December 2026 | **Fixed and released in 6.0.3**, the same day, cut from 6.0.2 with this fix only, and this write-up published. |

Upgrading to 6.0.3 (or any later release) is the fix. Nothing else needs doing.

## The short version

Since 5.1.0, **departments are access**: an analyst in a team that is linked to departments sees only those departments' tickets (plus tickets with no department, their own, their teams' and ones they watch - see `includes/ticket_department_scope.php`).

The People module's ticket lists did not apply that rule. A **person's page** listed every ticket that person raised, and a **company's page** every ticket of the company, judged by company only. So an analyst could see the **subject, status, priority and owner** of tickets in departments their team cannot open. Opening such a ticket was always refused. The **company cards** on the People start page counted those tickets too.

**Who could see it:** a signed-in analyst with the People and Tickets modules, in a team linked to departments, looking at someone whose tickets sit in other departments. Installs where nobody is in a team linked to a department, and administrators, were not affected.

## What was wrong

`peopleTickets()` in `includes/people.php` scoped by company only:

```php
[$scope, $args] = peopleScope($conn, $analystId, 't.tenant_id');
```

`peopleScope()` is the company rule. The department rule, `ticketDepartmentScopeSql()`, sits **beside** the company rule rather than inside it - on purpose, because the company helper is also used on tables without a department - so every query that reads the `tickets` table has to add it. This one did not.

## The fix

Both ticket reads in `includes/people.php` - the list on a person's or company's page, and the company cards' counts - add the department rule beside the company one:

```php
// TRAP: departments are access too (includes/ticket_department_scope.php) - a
// ticket list must apply the department rule beside the company one, or a person's
// page lists tickets (subject, status, owner) the reader may not open.
require_once __DIR__ . '/ticket_department_scope.php';
[$dept, $dArgs] = ticketDepartmentScopeSql($conn, $analystId, 't');
$scope .= $dept;
$args = array_merge($args, $dArgs);
```

The forms section on a person's page already checked each linked ticket with `analystCanAccessTicket()`, and needed nothing.

## How it was tested

`tests/people-ticket-departments.php` (new, 9 checks): two ZZ departments, a ZZ team linked to one of them, an analyst in that team and one in no team, a ZZ person with a ticket in each department.

- **Before the fix:** the team member's view of the person lists the other department's ticket, counts it, disagrees with `analystCanAccessTicket()`, and the company cards count it - 4 failures.
- **After:** 9 of 9 - the team member sees only their department's ticket, the unrestricted analyst both (positive control), and for every analyst and ticket the list agrees with opening it.

The other People tests pass on 6.0.3: scope 26, groups 18, organisation chart 94 and its API 43, plus `ticket-department-scope` 24.

## Files

| File | Change |
|---|---|
| `includes/people.php` | `peopleTickets()` and the company cards' ticket counts add `ticketDepartmentScopeSql()` |
| `tests/people-ticket-departments.php` | new |

## Related

- [Departments and tickets (Security)](Security)
- [People - developer guide](People-Developer-Guide)
- [Bugs resolved](Bugs-Resolved)
- [Code traps](Code-Traps)
