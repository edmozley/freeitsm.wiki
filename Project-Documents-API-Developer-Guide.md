# Project documents in the API — Developer Guide

**5.1.0 · [#287](https://github.com/edmozley/freeitsm/issues/287) (proposal by @cloudcogsio) · Reference: [REST API: Projects → Documents](REST-API-Projects#documents-510) · Design: [Project documents in the API](Project-Documents-API-Design) · Security: [API threat protection — Developer Guide](API-Threat-Protection-Developer-Guide)**

**Contracts too** *(next release, [#606](https://github.com/edmozley/freeitsm/issues/606))*: the same five routes under `/contracts/{id}/documents` - see [Contract documents](#-contract-documents-606) below and [REST API: Contracts → Documents](REST-API-Contracts#-documents-next-release-606).

## 🔑 The one-line version

The rules for adding, attaching and removing documents moved out of the three browser endpoints into **`DocumentsService`** (`includes/services/documents.php`); the browser endpoints and **`api/v1/resources/project_documents.php`** both call it, acting as an analyst with that analyst's modules. The content route adds its own permission and the download guard.

## 📁 Files

| File | What |
|---|---|
| `includes/services/documents.php` | `DocumentsService::add()`, `attach()`, `detach()`, `listFor()`, `isOn()`, `referenceReady()` |
| `api/documents/save.php`, `attach.php`, `unlink.php` | The Documents panel - now thin wrappers around the service; responses unchanged |
| `api/v1/resources/project_documents.php` | The five routes; the shared `apiSerializeDocumentAt()` and `apiStreamDocument()` (#606) |
| `api/v1/resources/contract_documents.php` | The five contract routes (#606) |
| `api/v1/lib/routes.php` | The routes (content also checks `documents.download` in the handler) |
| `api/v1/spec.json`, `lib/openapi_schemas.php` | Catalogue entries; `ProjectDocument` and `ContractDocument` schemas |
| `includes/projects/assistant.php` | `projectAssistOverview()` lists document **titles** (MCP, War Room, project assistant) |

## 🧩 The service

```php
// Acting as an analyst - a signed-in person, or the analyst a key acts as.
$allowed = modulesWithoutSwitchedOff($conn, getAnalystAllowedModules($conn, $analystId));   // null = all

$r = DocumentsService::add($conn, $analystId, $allowed, 'project', $projectId, [
    'file'             => $_FILES['file'],          // OR
    'external_url'     => 'https://...',            // a link (http/https only)
    'title'            => 'Network design',
    'description'      => '...',
    'client_reference' => 'pmtool:doc:4411',        // optional retry key
    'tenant_id'        => $projectTenantId,         // the document's company (default: the analyst's active one)
]);
// ['id' => 123, 'replayed' => false]

DocumentsService::attach($conn, $analystId, $allowed, 'project', $projectId, $documentId);
$gone = DocumentsService::detach($conn, $analystId, $allowed, 'project', $projectId, $documentId);  // true = last link
$page = DocumentsService::listFor($conn, $analystId, $allowed, 'project', $projectId, $offset, $limit, $reference);
```

🔴 **Access first, before any file is written** - `documentCanWriteParent()` runs before `uploadStoreFile()`. `ServiceError` kinds: `forbidden` (the record - the same whether it does not exist or is not yours), `not_found` (the document), `validation`, `conflict` (`reference_conflict`).

### Retries: `client_reference`

```sql
ALTER TABLE documents
    ADD client_reference VARCHAR(128) CHARACTER SET ascii COLLATE ascii_bin NULL,
    ADD UNIQUE KEY uq_documents_client_reference (uploaded_by_id, client_reference);
```

Unique **per uploader**. A second `add()` with the same reference returns the first document (`replayed: true`) when it is on the same record and is the same thing (same name and SHA-256 for a file, same URL for a link) - the just-written copy is deleted - otherwise `reference_conflict`. Same pattern as Change evidence (#194).

## 🌐 The routes

```php
['GET',    '#^/projects/(\d+)/documents$#',                ['projects', 'read'],   'apiProjectDocumentsList'],
['POST',   '#^/projects/(\d+)/documents$#',                ['projects', 'update'], 'apiProjectDocumentsCreate'],
['POST',   '#^/projects/(\d+)/documents/(\d+)/link$#',     ['projects', 'update'], 'apiProjectDocumentsLink'],
['GET',    '#^/projects/(\d+)/documents/(\d+)/content$#',  ['projects', 'read'],   'apiProjectDocumentContent'],   // + documents.download
['DELETE', '#^/projects/(\d+)/documents/(\d+)$#',          ['projects', 'update'], 'apiProjectDocumentsDelete'],
```

Every handler starts with `apiLoadProject()` - company scope **and** members-only visibility, 404 otherwise. A document is only ever reached **through its project**: `DocumentsService::isOn($conn, $did, 'project', $pid)` or 404, so the content route never serves a document by id alone.

The content route checks the record, then hands over to the shared `apiStreamDocument()` (since #606, so projects and contracts cannot drift apart):

```php
apiLoadProject($conn, $apiKey, $pid);
apiRequirePermission($apiKey, 'documents', 'download');
$doc = apiProjectDocumentRow($conn, $pid, $did);                      // on this project, or 404
if (!documentCanView($conn, (int)$apiKey['analyst_id'], apiDocAllowedModules($conn, $apiKey), $did)) apiError(404, 'not_found', 'Document not found on this project.');
apiStreamDocument($conn, $apiKey, $doc, $did);
```

`apiStreamDocument()`: a Files link is 409; a link is recorded as `follow` and answered as JSON (never a redirect); a file runs `apiDownloadGuard()` **before** a byte is read, then `apiDownloadRecord()`, then streams it as `application/octet-stream`, `nosniff`, attachment, `no-store`. `TRAP:` in the code - one copy, so no record type can be a way round the download limits.

**Parity, not more:** attaching uses `documentCanWriteParent()` exactly as the app does - anyone who can see a project can add to its Documents panel; the API does not add the project's *who may change* rule on top.

## 📎 Contract documents (#606)

`api/v1/resources/contract_documents.php` is the project file with the record swapped:

```php
['GET',    '#^/contracts/(\d+)/documents$#',                         ['contracts', 'read'],   'apiContractDocumentsList'],
['POST',   '#^/contracts/(\d+)/documents$#',                         ['contracts', 'update'], 'apiContractDocumentsCreate'],
['POST',   '#^/contracts/(\d+)/documents/(\d+)/link$#',             ['contracts', 'update'], 'apiContractDocumentsLink'],
['GET',    '#^/contracts/(\d+)/documents/(\d+)/content$#',          ['contracts', 'read'],   'apiContractDocumentContent'],
['DELETE', '#^/contracts/(\d+)/documents/(\d+)$#',                  ['contracts', 'update'], 'apiContractDocumentsDelete'],
```

- Every handler starts with **`apiLoadContract($conn, $cid, $apiKey)`** (note the argument order differs from `apiLoadProject`): the key's companies through `contractVisibilitySqlForScope()`, which also covers a customer contract's company (#153). 404 otherwise.
- `DocumentsService` is called with parent type `'contract'` - the registry entry in `includes/documents.php` already applies `contractCanView()`, exactly as the panel.
- **The document's company is the contract's**, not the key analyst's active one (the panel's default), because an API key has no "company I am working in":

```php
'tenant_id' => contractStoreTenant($conn, contractTenantOf($conn, $cid)),   // the contract's company (NULL = Default)
```

- The serializer is shared: `apiSerializeDocumentAt($r, '/api/v1/contracts/' . $cid . '/documents/')`, so a contract document has exactly a project document's fields.

### Design decisions (22 Dec 2026)

| Decision | Options | Chosen | Why | Who |
|---|---|---|---|---|
| Shape | new routes of its own / **the same as projects (#287)** | same | the requester asked for "similar to #287"; one way to do documents in the API | the request |
| Permissions | a new `contract_documents` permission / **`contracts.read` / `contracts.update`, plus `documents.download`** | as projects | adding a document is changing the contract, as in the app; downloads keep their own permission | me (consistency) |
| The document's company | the key analyst's active company / **the contract's** | the contract's | an API key has no active company; the document belongs with its contract | me |
| Download code | copy it / **one shared `apiStreamDocument()`** | shared | the download guard must not be skippable by a second copy | me |
| Large files in pieces (`/uploads`) | add a `contract_document` purpose now / **not now** | not now | projects do not have it either; contract documents are usually small PDFs; can follow if asked | me |

## 🤖 The AI overview

`projectAssistOverview()` - shared by the MCP `project_overview` tool, Warbot and the project assistant - lists up to 20 document **titles** (with *link* for a link and the date added) through `DocumentsService::listFor()` as the asking analyst. Never a URL, never contents; any failure leaves the section out.

## 🧪 Test

`tests/contract-documents-api.php` (26, #606) - upload, the contract's company on the document (Default and another company), retry (200 / 409), link, javascript: refused, read-only key refused (403), list, `?client_reference=`, the app sees it, the download permission, exact bytes, the access log row, link content, the download guard (429), another contract's document / an unknown contract / a contract in a company the key is not limited to (404), attach (201, again 200), remove (lives on / last link / again 404). It adds a temporary ZZCD company so the company check really runs on a single-company install.

`tests/project-documents-api.php` (45) - upload, retry (200 / 409), link, javascript: refused, list, `?client_reference=`, the permission, exact bytes, the access log row, link content, another project's document / a members-only project / an unknown project (404), attach, remove (lives on / last link), plus the threat-protection checks. The browser endpoints are covered by `tests/document-permissions.php` (22), unchanged.

---

**See also:** [Documents](Documents) · [REST API — how it works](REST-API)
