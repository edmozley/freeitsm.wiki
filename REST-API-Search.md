# 🔎 REST API: Search

The usage guide for **`GET /api/v1/search`** - [Global Search](Global-Search) for other systems. Mirrors the interactive documentation at **System → API → Documentation**.

> [!NOTE]
> New to the API? The basics table on **[REST API: Tickets](REST-API-Tickets)** covers the base URL, authentication, the response envelope, error codes and rate limits - identical across all modules.

| | |
|---|---|
| 🔌 **Only while Global Search is on** | Off (System → Search): **404**, and not listed by `GET /api/v1/`. |
| 🔐 **No permission of its own** | Each kind of record is included only if the key can **read** it: `tickets.read`, `tasks.read`, `changes.read`, `problems.read`, `contracts.read`, `projects.read`, `knowledge.read`, `documents.read`. Internal notes need `ticket_notes.read`. A key that can read none of them gets **403**. |
| 👤 **As the key's analyst** | Never wider than the key, nor than its analyst: the analyst's modules now, the analyst's companies cut by the key's own list, the department rule, members-only projects, Knowledge access lists. |
| 🧾 **References, not text** | Each record: type, id, title, reference, company, created date, link, and a short matched line. |

## Request

```
GET /api/v1/search?q=vpn%20in:tickets&limit=20&offset=0
Authorization: Bearer <key>
```

| Parameter | |
|---|---|
| `q` (required) | Words, `"exact phrases"`, `-excluded`, and optionally `in:<group>` (tickets, tasks, changes, problems, contracts, projects, knowledge, documents; repeatable), `after:YYYY-MM-DD`, `before:YYYY-MM-DD` (created date, inclusive, UTC), `company:<name>` or `company:"Two Words"`. Cut at 1,000 characters. |
| `limit`, `offset` | With exactly one `in:`: the page size (default 20) and where to start. |

## Response

Without exactly one `in:` - grouped, the best three per group:

```json
{ "data": { "ok": true, "groups": [ { "group": "tickets", "total": 3, "results": [ { "type": "ticket", "id": 412, "title": "Cannot connect to VPN from home", "reference": "OHE-289-99662", "company_name": null, "created": "2026-11-02", "link": "tickets/?ticket_id=412" } ] } ] } }
```

With exactly one `in:` - a flat ranked list: `data.results`, `data.total`, `data.limit`, `data.offset` and `data.next_offset` (the offset of the next page, `null` on the last).

A query with nothing searchable (only short words, or only `in:`/`after:`) answers `ok: false` with a `reason` and the words dropped.

## See also

- [Global Search](Global-Search) · [Global Search - Developer Guide](Global-Search-Developer-Guide#the-rest-and-mcp-scope---searchscopeforapikey)
- [MCP server](MCP-Server) - `global_search` for AI assistants
