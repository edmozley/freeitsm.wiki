# Hyper-V and Failover Cluster discovery - design (#199)

> **Status: proposal - nothing here is built yet.** This page sets out how I plan to build [issue #199](https://github.com/edmozley/freeitsm/issues/199), and why, before any code is written, so the approach can be checked first. Comments on the issue are welcome - especially on the questions in [section 9](#9-questions-for-the-people-who-run-hyper-v), because I do not have a Hyper-V estate to test against.

**The request**, from [issue #199](https://github.com/edmozley/freeitsm/issues/199) (raised by @Dr4inder):

> *"A separate VM list alone would still leave us maintaining the same infrastructure topology manually."*

## In plain words

The issue asks for three things, and they are different sizes:

1. **See Hyper-V in Assets → Servers.** A small, read-only PowerShell collector on a Windows management server reads the Hyper-V hosts, the Failover Clusters and their VMs, and **sends** the result to FreeITSM over HTTPS. FreeITSM cannot reach in and ask - especially when it runs in Docker on Linux - so the collector pushes, and the Servers page shows **when it last heard** rather than offering a Sync button that could not do anything.
2. **Build the CMDB from it.** Turn what was discovered into configuration items and relationships - *this VM runs on this host, which is a member of this cluster* - instead of somebody drawing it by hand. Switched on deliberately, after a preview, and never overwriting what people typed.
3. **A more honest "If this failed".** Today, if a host fails, every VM on it is simply "affected". In a two-node cluster that is misleading: the VMs will probably restart on the other node. The impact view should be able to say **may be interrupted**, **redundancy reduced** and **unknown**, not only **affected**.

I propose building them as **three phases**, each useful on its own and each switched off until an administrator turns it on - and building the second and third **for every hypervisor, not just Hyper-V**.

---

## 1. Is this a natural extension, or a second system?

A natural extension, provided it does not become a **fourth separate hypervisor integration**.

FreeITSM already brings in VMware vCenter, Proxmox VE and VMware Cloud Director. Each is its own code path with its own tables, and none of them reaches the CMDB. If Hyper-V were built the same way, the CMDB mapping and the redundancy-aware impact would then have to be built **once per hypervisor**. So the shape of this design is:

| Part | What it is | Who benefits |
|---|---|---|
| **A** | A shared **virtual estate** model - connections, hosts, clusters, VMs - fed by sources that **push** (Hyper-V first) and, later, the existing ones that pull | Hyper-V now; vCenter, Proxmox and Cloud Director when they move onto it |
| **B** | **Source-bound CIs**: a CI that FreeITSM keeps in step with one discovered object, through a preview, without touching manual data | Any source in the virtual estate - and, later, the asset ↔ CI link of [#201](Asset-CI-Link-Design) |
| **C** | **Redundancy-aware impact**: a small addition to the CMDB's impact rules, so membership of a redundant group is not treated like a single point of failure | Any cluster in the CMDB, discovered or drawn by hand |

The issue itself asks for this: *"Reuse the existing Servers view, source identification, connection settings, permissions and background-job health infrastructure wherever appropriate"*, and redundancy semantics *"could be reusable for other hypervisors"*.

---

## 2. What FreeITSM does today

**Hypervisors** ([developer guide](Proxmox-and-Cloud-Director-Developer-Guide)):

- **vCenter** is one install-wide connection stored in settings, synced only when somebody presses **Sync hypervisors** (`api/assets/get_vcenter.php`, into `servers`). **Proxmox** and **Cloud Director** have their own connection tables, crons and VM tables (`proxmox_connections` / `proxmox_nodes` / `proxmox_vms`, `vcloud_connections` / `vcloud_vms` / `vcloud_edge_gateways`). There is **no shared abstraction**: `api/assets/sync_hypervisors.php` loops over a hard-coded list and `api/assets/get_servers.php` merges the three for the Servers page.
- **Identity is a stable source id** - vCenter's moref, Proxmox's `(connection_id, vmid)`, Director's `(connection_id, vm_uuid)` - so a rename updates the name and a migration updates the host. **No placement history** is kept.
- **Removed VMs are deleted.** Proxmox and Director only remove VMs from lists that came back complete, with a guard that refuses to delete if fewer than half the known VMs were seen. vCenter has no such guard.
- **No company.** None of these tables has a `tenant_id`; the Servers page shows every source to anyone with Assets.
- **Not linked to assets or the CMDB** at all.

**Pushed data** ([REST API - Assets](REST-API-Assets)): the 3.12.0 inventory ingest already has exactly the rules a collector needs - a named `source` owned by whoever first reports under it, `observed_at` per report, **complete / partial / omitted** sections, **stale** and **replayed** reports recognised, a failed section rolled back on its own (`207`), and a narrow `asset_inventory.create` permission on a company-scoped key. But it works **one asset at a time, by asset id**, and has no hosts, clusters or VMs.

**The inventory agent** (`scripts/Invoke-AssetInventory.ps1`, [Inventory agent](Inventory-Agent)) shows the collector pattern already works in the field, including `-OutputFile` (write the report, send nothing) and certificate pinning.

**Background job health** ([design](Background-Job-Health-Design)) watches FreeITSM's **own** scheduled jobs. It has no idea of *"a source that should have reported by now"*.

**The CMDB** ([impact analysis developer guide](CMDB-Impact-Analysis-Developer-Guide)):

- Classes, typed properties and relationship types are configurable; each relationship type says which way impact travels (`impact_direction`: `none`, `to_from`, `from_to`).
- `cmdbBlastRadius()` walks containment, those relationships and `spreads_impact` properties, breadth first, and marks every object it reaches as affected with its hop count. **There is no notion of redundancy, quorum or severity.**
- **Nothing creates CIs automatically**, and a CI does not record **where it came from** - there is no external id, source or "managed by import" marker.
- Deleting a CI deletes its **containment subtree** (`parent_id`). The issue is right that membership and placement must be relationships, not containment.

---

## 3. Part A - the virtual estate, and Hyper-V as its first pushed source

### What a person sees

- **Assets → Settings → Hyper-V** (a new tab, next to Proxmox and Cloud Director): **Add** a connection - a name, **the company it belongs to** (see [section 9](#9-questions-for-the-people-who-run-hyper-v), question 4), and **how often the collector should report**. Saving shows the command to run on the Windows server and creates a **narrow API key** for it - one that can only submit this connection's reports.
- **Assets → Servers** lists the Hyper-V hosts' VMs beside vCenter, Proxmox and Cloud Director, with **host**, **cluster** and **state**. A **Hosts and clusters** view adds the hosts, the cluster nodes and their state, and the cluster roles.
- For a pushed source there is **no Sync button**. Instead: **Last report received 09:14**, **expected every 15 minutes**, and **Late** or **Overdue** when it is not. A report that could not read part of the estate says which part, and those VMs show as **not confirmed since** their last good read rather than vanishing.
- **System → Background jobs** lists each pushed connection beside FreeITSM's own jobs, so an overdue collector is unhealthy in the same place a stopped cron is.

### The collector

`scripts/Invoke-HyperVInventory.ps1`, beside the existing inventory agent:

- **Read-only.** It only calls `Get-*` cmdlets - from the **Hyper-V** module (`Get-VMHost`, `Get-VM`, `Get-VMHardDiskDrive`, `Get-VMNetworkAdapter`) and the **FailoverClusters** module (`Get-Cluster`, `Get-ClusterNode`, `Get-ClusterGroup`, `Get-ClusterResource`, `Get-ClusterQuorum`). It never starts, stops, moves or changes anything. No SCVMM.
- **Runs on a Windows management server** as a scheduled task, under an account that can read the hosts and clusters (a group-managed service account is the natural choice). Nothing needs installing on the FreeITSM server.
- **One report per run**, covering the hosts and clusters listed for it. A host or cluster it cannot reach is **named in the report** as unreadable, not left out silently.
- **`-OutputFile`** writes the report and sends nothing; **`-Redact`** replaces names and addresses with stable placeholders, so a report can be shared to help build and test this without exposing anybody's estate.
- **Certificate pinning** and the same TLS handling as the inventory agent.

> ⚠️ The cmdlet names and the identifiers below are the ones Microsoft documents. Which of them hold steady through **live migration, failover, export and re-import** in a real cluster is exactly what I want to confirm with sample reports before relying on it ([section 7](#7-testing-without-a-hyper-v-estate)).

### The report

`POST /api/v1/virtual-estate/{connection}/reports` (new; permission `virtual_estate.create`, which nothing else grants). It reuses the inventory ingest's rules rather than inventing new ones:

| Field | Meaning |
|---|---|
| `schema_version`, `observed_at` | As the inventory ingest: an older report than the newest applied is **stale**; the same time and content is **replayed** (safe to retry for ever); the same time with different content is a **conflict** |
| `collector` | Name, version and the server it ran on - shown on the connection |
| `sections` | `clusters`, `cluster_nodes`, `cluster_roles`, `hosts`, `vms`, `vm_disks`, `vm_networks` - each **complete**, **partial** or left out, as in the inventory ingest |
| `unreadable` | The hosts or clusters that could not be read, with the error |

Every object carries the **stable identifier the source gives it** - a VM's `Id` (a GUID), a cluster group's `Id`, a host's name within its cluster - plus its current **owner node** or **host**, its **state**, and what was readable about it (CPU, memory, disks, guest addresses). Anything the collector could not read is sent as **unknown**, never as empty or zero.

**Removal is not deletion.** A VM missing from a **complete** report for its host is marked **not seen since** that report, not deleted. A VM on an **unreadable** host is left exactly as it was, marked **not confirmed**. Only an administrator, or a retention setting (off by default), removes not-seen objects. This is acceptance criterion 4, and it is stricter than today's Proxmox and Director syncs on purpose.

### Storage

New tables named for the estate rather than for Hyper-V - `virt_connections`, `virt_clusters`, `virt_hosts`, `virt_vms`, `virt_cluster_roles`, `virt_vm_disks`, `virt_vm_networks` - each with `connection_id`, the source's `external_id` (unique per connection), `first_seen_at`, `last_seen_observed_at`, `not_seen_since` and `tenant_id` from the connection. A VM's current host and cluster are columns; **each change of placement is a row in `virt_placements`**, so live migrations and failovers have a history.

The existing vCenter, Proxmox and Cloud Director data stays where it is for now. Moving them onto this model is a follow-up, done one at a time, so that Parts B and C then apply to them too ([section 10](#10-the-order-to-build-it-in)).

---

## 4. Part B - source-bound CIs

### What a person sees

**Assets → Settings → Hyper-V → (a connection) → CMDB**, off by default:

1. **Choose the classes**: which CMDB class a **cluster**, a **host**, a **VM** and a **cluster role** become. FreeITSM offers to create sensible ones (*Cluster*, *Hypervisor host*, *Virtual machine*, *Cluster role*) if the install has none.
2. **Choose the relationship types**: *member of* (host → cluster), *runs on* (VM → host, the **current placement**) and *role in* (cluster role → cluster) - again offering to create them, with the right impact settings.
3. **Preview.** FreeITSM works out what it would do and lists it: **create** these CIs, **keep** these already bound, **possible matches** to confirm (an existing CI of that class with the same name), and **conflicts** to resolve. Nothing is written yet.
4. **Confirm the possible matches** one by one - **Bind to this CI** or **Create a new one**. A name alone is never treated as proof (the issue's own rule).
5. **Turn it on.** From then on each report keeps the CMDB in step.

A source-bound CI shows **Discovered by Hyper-V - Production cluster, last seen 09:14** on its page.

### The rules

- **The binding is the identity.** A new table, `cmdb_object_sources`, ties a CI to one discovered object (`connection_id`, object kind, `external_id`) - one CI per discovered object, one discovered object per CI. A rename, a live migration or a failover changes the object, not the binding, so **the same CI is kept** (acceptance criterion 3).
- **Only the source's own things are changed.** The sync may update the CI's name and a few clearly labelled discovered properties, and it manages **only the relationships it created** - recorded in `cmdb_relationship_sources`. Owners, criticality, other properties, and every relationship people added (the VM's applications and services) are never touched. Those existing downstream relationships are what make impact reach the business (criterion 6).
- **Migration moves one edge.** When a VM's host changes, the sync replaces its managed *runs on* relationship; it never creates a second CI.
- **Relationships, never containment.** Nothing is filed under a host with `parent_id`, so deleting a host's CI can never cascade to its VMs (the issue's point).
- **Missing is not deleted.** A VM that is **not seen** keeps its CI, marked as such; an administrator decides. Ambiguous changes - a binding whose object reappears with a different identity, a match that no longer fits - go to a **review list**, like the [asset review](Asset-Review) one, never resolved silently (criterion 5).
- **Companies.** A source-bound CI is created in the connection's company, and the CMDB's existing same-company rule applies to every relationship the sync makes.
- **Assets stay separate.** If a VM also has the inventory agent and is an asset, [#201's link](Asset-CI-Link-Design) joins the asset and the CI. This design does not link them automatically; #201 left automatic linking by integrations for exactly this design, and it can follow once both exist.

---

## 5. Part C - redundancy-aware impact

### The problem in one example

A two-node cluster, **NodeA** and **NodeB**, with **VM1** currently on NodeA, and the *Payroll* application depending on VM1. Today, *"If NodeA failed"* says VM1 and Payroll are **affected** - which is too strong, because the cluster will try to restart VM1 on NodeB - and it says nothing about the cluster now having **one node left**.

### The proposal

Two small additions to the CMDB, both usable with or without discovery:

1. **A relationship type can be marked _redundant membership_** - for *member of*. Losing **some** members of the group makes the group **redundancy reduced**; losing **all** of them makes it **affected**.
2. **A relationship type can be marked _placement_ with failover** - for *runs on*. When the host fails, the CI placed on it is **may be interrupted** if its group still has another member that is not known to be down, and **affected** if it has none.

The impact view then grades every CI it reaches, and shows the path that gave each grade:

| Grade | Means | Example |
|---|---|---|
| **Affected** | Nothing in the model suggests it survives | The cluster's quorum or a shared disk every role depends on fails |
| **May be interrupted** | It may stop, and a failover or restart elsewhere is possible | VM1 when NodeA fails, with NodeB still a member |
| **Redundancy reduced** | It keeps working, with less spare capacity | The cluster when one of two nodes fails |
| **Unknown** | The model does not have the facts to say | A node whose state the last report could not read |

Downstream, a CI inherits the **most certain grade** among the paths that reach it, so *Payroll* above is **may be interrupted** - not affected, and not silent.

**What it deliberately does not do:**

- **Predict that a failover will succeed.** It has no knowledge of capacity, placement rules or quorum maths, and says so. "May be interrupted" is as far as it goes - the issue's own words.
- **Act on anything.** It is a what-if view. It never opens or closes incidents, and never changes a status-page service. Predicted impact stays separate from an observed outage (criterion 6).

---

## 6. The issue's acceptance criteria

| # | Criterion | Where |
|---|---|---|
| 1 | Hyper-V VMs beside the other sources, with placement and freshness | Part A |
| 2 | Mapping enabled after reviewing matches, classes and relationship types | Part B, steps 1-5 |
| 3 | Imports, renames and migrations keep identities, no duplicates, manual data kept | Part B, *The rules* |
| 4 | A failed or partial read keeps previous data as stale or unknown | Part A, *Removal is not deletion* |
| 5 | Updates and removals scoped to the connection and company; ambiguity to review | Parts A and B |
| 6 | Impact reaches linked applications and services, explains the path, grades the outcome | Part C |
| 7 | Tests: migration, node failure with failover, cluster-wide loss, stale reads, conflicts, isolation | [Section 7](#7-testing-without-a-hyper-v-estate) |
| 8 | Read-only collection, protected credentials, narrow ingest, nothing changes until enabled | Part A (the collector and the key), Parts B and C (off by default) |

---

## 7. Testing without a Hyper-V estate

I do not have Hyper-V or a Failover Cluster to test against, so this is built to be testable without one:

- **FreeITSM's side is tested with reports, not hosts.** Every scenario in criterion 7 is a sequence of reports: a migration (the same VM id on a new host), a node down with a failover, a cluster-wide loss, a partial read, a renamed VM, a re-imported VM with a new id, two companies. The same approach `tests/hypervisor-sync.php` uses for Proxmox and Director.
- **Real reports make the fixtures.** The collector's `-OutputFile -Redact` produces a report with names replaced, which I would turn into those test cases. The more varied - standalone hosts, a two-node cluster, a larger one, a VM mid-migration - the better.
- **The collector is tested where it runs.** Its own read-only commands can only be proven against a real estate, which is why I would like a volunteer (section 9).
- **Optional:** a small Windows Server cluster in a cloud VM with nested virtualisation, if a live end-to-end run is ever needed.

---

## 8. Found while mapping it

- **vCenter's sync deletes on a partial read.** If the host lookup fails, `api/assets/get_vcenter.php` swallows the error, deletes the ESXi host rows and writes VMs with an empty host. Proxmox and Director refuse to delete on a partial read; vCenter should too. A small fix in its own right, before any of this.
- **[REST API - Assets](REST-API-Assets)** still says assets are *"install-wide - a key's company scope does not restrict them"*; the code does apply the key's company scope. The page needs correcting.
- **[Background job health - design](Background-Job-Health-Design)** says the Proxmox and Cloud Director jobs have no protection against overlapping runs; their crons now take a database lock.

---

## 9. Questions for the people who run Hyper-V

1. **Scale.** Roughly how many standalone hosts, clusters, nodes per cluster and VMs? It decides whether one report per run is fine or reports should be split per cluster.
2. **Where the collector would run**, and as which account. Is Windows PowerShell 5.1 there, or PowerShell 7? Can the account read every host and cluster, or would it need delegated read rights?
3. **Would you share a redacted report** (`-OutputFile -Redact`) from your estate, and run a test build of the collector? That is how this gets tested against something real.
4. **Companies.** Does one Hyper-V estate belong to one company, or do shared clusters host VMs for **several** companies? One company per connection is simple; several needs a rule per VM (a naming convention, a note, a cluster role) and is a bigger piece of work.
5. **Identity in practice.** In your experience, does a VM's `Id` survive everything you do - live migration, failover, storage migration, backup and restore, export and import? Which events give a "new" VM that is really the same one?
6. **Storage.** Should Cluster Shared Volumes or Storage Spaces Direct be modelled as CIs (so "this CSV failed" has impact), or is that out of scope for a first version?
7. **The CMDB you have.** Which classes and relationship types do you use today for clusters, hosts and VMs? Part B should bind to those rather than force new ones.
8. **The inventory agent.** Do your VMs also run FreeITSM's inventory agent? If so, [#201's link](Asset-CI-Link-Design) is what joins the VM's asset and its CI.
9. **Grades.** Do the four grades in Part C - affected, may be interrupted, redundancy reduced, unknown - match how you think about it, or is something missing?

---

## 10. The order to build it in

1. **Part A** - the collector, the report endpoint, the virtual estate tables, Hyper-V in Servers, and pushed-source health. Usable on its own: the issue's first acceptance criterion.
2. **Part B** - source-bound CIs, the preview and review list. Needs Part A; benefits from #201's link existing.
3. **Part C** - redundancy-aware impact. Independent of A and B (it works on CMDB relationships people draw by hand), so it could come earlier if that is more useful.
4. **Later, one at a time:** move vCenter, Proxmox and Cloud Director onto the virtual estate model, so Parts B and C apply to them too.

Each step would ship in a release once it is done, and each is off until an administrator turns it on.

---

## 11. Deliberately out of scope

- **Any VM or cluster control** - starting, stopping, migrating, draining, failing over. Read-only, as the issue asks.
- **SCVMM**, and anything installed on the hosts themselves.
- **Monitoring.** Discovery is not a health check: it never opens, closes or changes incidents or status-page services.
- **Predicting failover success** - capacity, placement rules, anti-affinity, quorum arithmetic.
- **Inventing application dependencies** from names or anything else. Applications and services are linked by people.
- **Moving the existing hypervisors** onto the new model - a follow-up, step 4 above.

---

## Related pages

- [Proxmox and Cloud Director - Developer Guide](Proxmox-and-Cloud-Director-Developer-Guide) · [Proxmox VE](Proxmox-VE) · [VMware Cloud Director](VMware-Cloud-Director) · [Assets](Assets)
- [REST API - Assets](REST-API-Assets) · [Inventory agent](Inventory-Agent) · [Inventory freshness](Inventory-Freshness) · [Asset review](Asset-Review)
- [CMDB](CMDB) · [CMDB - Developer Guide](CMDB-Developer-Guide) · [CMDB impact analysis - Developer Guide](CMDB-Impact-Analysis-Developer-Guide)
- [Linking an asset to its configuration item - design (#201)](Asset-CI-Link-Design) · [Background job health - design (#182)](Background-Job-Health-Design)
- [Multi-tenancy - Developer Guide](Multi-Tenancy-Developer-Guide)
