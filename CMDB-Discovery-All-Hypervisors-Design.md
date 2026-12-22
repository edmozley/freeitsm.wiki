# CMDB discovery for every hypervisor - design

**Status: PROPOSAL** (22 December 2026). Nothing is built. [Enterprise readiness roadmap](Enterprise-Readiness-Roadmap), phase 2. Step 4 of the agreed [Hyper-V and cluster discovery design](Hyper-V-and-Cluster-Discovery-Design#10-the-order-to-build-it-in). Questions at the end.

---

## The need

Organisations rarely run one hypervisor. They want the CMDB to be built and kept in step from **all** of them - VMware vCenter, Proxmox, Cloud Director and Hyper-V - with the same rules, and an answer to the question every multi-source CMDB meets: **when two sources describe the same thing, which one wins?**

## What exists today

| Source | How FreeITSM reads it | Where the data goes | Builds the CMDB? | Redundancy-aware impact? |
|---|---|---|---|---|
| Hyper-V and Failover Clusters | a collector **pushes** reports ([Hyper-V discovery](Hyper-V-Discovery)) | the **virtual estate**: `virt_connections`, `virt_clusters`, `virt_hosts`, `virt_vms`, `virt_placements`, `virt_storage_volumes`... | ✅ source-bound CIs (`cmdb_object_sources`, `virt_cmdb_mappings`, preview and review list) | ✅ |
| Proxmox VE | scheduled **pull** (`cron/proxmox_sync.php`, PR #167) | its own tables: `proxmox_connections`, `proxmox_nodes`, `proxmox_vms` | ❌ | only for relationships drawn by hand |
| VMware Cloud Director | scheduled **pull** (`cron/vcloud_sync.php`) | `vcloud_connections`, `vcloud_vms`, `vcloud_edge_gateways` | ❌ | as above |
| VMware vCenter | read from Assets -> Servers (`api/assets/sync_hypervisors.php`), with a connection test (#445) | the Servers view | ❌ | as above |

The Hyper-V design made Parts B (source-bound CIs) and C (redundancy-aware impact) **for every hypervisor**; only the moving of the other three onto the virtual estate was left for later.

## The shape

### 1. One model: each source fills the virtual estate

Each existing sync gains an **adapter** that writes what it finds into the virtual estate tables, in the same shape the Hyper-V report does: a connection, clusters (vSphere clusters, Proxmox clusters, Cloud Director's provider VDCs), hosts (ESXi hosts, Proxmox nodes), VMs, where each VM runs now (placements) and whether it is highly available (vSphere HA, Proxmox HA groups).

- The existing screens and tables **keep working**, one source at a time, until each adapter is proven; then the Servers view reads the virtual estate for that source.
- Pull sources keep pulling; Hyper-V keeps pushing. The virtual estate does not care how the data arrived.
- Once a source is in the virtual estate, **CMDB building, the preview, the review list, the From discovery card and redundancy-aware impact** work for it with no further code - that is the point of the model.

### 2. Which source wins

Two sources often describe one VM: Cloud Director and the vCenter beneath it; a VM moved from Hyper-V to Proxmox; a VM that is also an asset from the agent or Intune.

- **Identity is the VM's own id**, never its name: the BIOS / instance UUID that every hypervisor reports. Two sources reporting the same UUID are the **same object**.
- **One source binds a CI.** A CI has one live binding at a time (the existing `cmdb_object_sources` rule). A second source seeing the same object is recorded as **also seen by**, shown on the From discovery card, and changes nothing.
- **Which source binds** is a **source order** an administrator sets per kind of thing (cluster, host, VM): for example *vCenter, then Hyper-V, then Proxmox, then Cloud Director* for VMs. Default: the source that bound it first keeps it.
- **Disagreements go to the review list**: two sources with the same UUID but different hosts at the same time, or one source losing sight of a VM while another still sees it - never resolved silently.
- **A VM that moves platform** (same UUID, new source) moves its binding to the new source in order, as one recorded period ending and another starting.
- **Assets stay separate**, as in the Hyper-V design: the asset and the CI are joined by [#201's link](Asset-CI-Link-Design), never merged.

### Settings

| Setting | Where | Default |
|---|---|---|
| Write this connection into the virtual estate | each connection (Proxmox, Cloud Director, vCenter) | off - existing behaviour until switched on |
| Build CMDB from this connection | each connection, as Hyper-V's | off |
| Source order for clusters, hosts, VMs | Assets -> Settings -> Discovery | first to bind keeps it |

### What changes for existing installs

Nothing until a connection is switched on to the virtual estate. Existing syncs, screens and data are untouched.

## The build, in stages

1. **vCenter** into the virtual estate - the most common enterprise hypervisor, and its clusters and HA map most directly onto the Hyper-V model.
2. **Proxmox**.
3. **Cloud Director** (it sits on top of vCenter, so it tests the source order and "also seen by").
4. The source order and the review cases for disagreements.

Each source ships when proven, off until switched on. Testing follows the Hyper-V design's approach - recorded reports and API answers replayed, since no real estate is available to the tests.

## Not in this

- Controlling VMs (start, stop, migrate) - read only, as before.
- Storage and network discovery beyond what each hypervisor reports about its VMs.
- Public cloud (Azure, AWS, GCP) - a separate idea; the same model would suit it.

## Questions

1. **vCenter first?** My recommendation, as above. Or is Proxmox more useful to the installs you know of?
2. **Default source order** - "first to bind keeps it" is the safest default (nothing moves on its own). Agree, or should a fixed order (vCenter > Hyper-V > Proxmox > Cloud Director) be the default?

## Decisions

| Date | Decision | Options | Chosen | Why | Who |
|---|---|---|---|---|---|
| 22 Dec 2026 | Model | a CMDB builder per hypervisor / **every source into the virtual estate** | virtual estate | the Hyper-V design built Parts B and C to be shared; one model, one set of rules | earlier design, confirmed by me |
| 22 Dec 2026 | Identity | name / **the VM's own UUID** | UUID | a name is a suggestion, never proof (the Hyper-V design's rule) | me |
| 22 Dec 2026 | Two sources, one CI | last report wins / **one binding, others "also seen by"** | one binding | the CMDB must not flip between sources | me |
