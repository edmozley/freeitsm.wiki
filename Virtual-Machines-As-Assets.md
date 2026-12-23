# Virtual machines as assets

> **New in the next release** ([#607](https://github.com/edmozley/freeitsm/issues/607)). How it is built: [VM assets - Developer Guide](VM-Assets-Developer-Guide). Step-by-step guide with screenshots (PDF): [Turning virtual machines into assets](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/guides/Virtual-Machines-As-Assets-Guide.pdf).

**Assets → Servers** lists every virtual machine that vCenter, Proxmox VE, VMware Cloud Director and Hyper-V report. Each of those VMs can now become an **asset**: one at a time, or a hundred at once. Once it is an asset it can be given an owner, a contract, a cost centre and tickets like any other asset. The asset shows its VM live, and when the VM disappears from its source the asset says so and offers to retire it.

---

## Turn VMs into assets

1. Open **Assets → Servers**.
2. **Tick the VMs** you want. The tick box in the header ticks every VM the search and filters show, so you can search for `web` and tick all your web servers in one go. A bar appears with the number ticked, **Clear** and **Create assets**.
3. Press **Create assets**.

![VMs ticked on the Servers page, with the Create assets button](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/607-servers-ticked.png)

4. Choose the **Asset type**, and a **Status** and **Location** if you like. The dialog remembers your last choice.
5. Before anything is done, the list says **what will happen to each VM**. Press **Create**.

![The Create assets dialog: one VM will be linked to an existing asset, two created, one skipped](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/607-create-preview.png)

To do just one VM, click its row and press **Create asset** in its details.

### What will happen to each VM

| The dialog says | Why |
|---|---|
| **Will be created** | No asset has this VM's name yet, so a new asset is made with the VM's name, the type you chose, memory and guest OS from the VM, and *Virtual machine* as its model. |
| **Will be linked to NAME** | An asset with exactly this name already exists in that company - usually because the server runs the [inventory agent](Inventory-Agent) or came from Intune. It is **linked**, never duplicated. |
| **Already an asset** | This VM was turned into an asset before. Running it again changes nothing. |
| **The name is longer than 50 characters** | Asset names are at most 50 characters. The VM is skipped rather than cut short, because two VMs whose names start the same way would otherwise become one asset name. Rename the VM, or add the asset by hand. |
| **Another selected VM has the same name** | Two VMs with one name (often the same VM seen through vCenter and Cloud Director). The first is used, the second skipped. |
| **The asset with this name is already linked to a different VM** | One VM, one asset. |
| **Two assets already have this name** | FreeITSM never chooses between them. [Merge](Asset-Review) or rename them first. |
| **Its source no longer reports it** | A Hyper-V VM that has not been seen in the latest report. |

### Which company the assets go in

On an install with several companies:
- **vCenter, Proxmox and Cloud Director** do not record a company, so the dialog asks which company their assets go in.
- **Hyper-V** connections belong to a company already, so a Hyper-V VM's asset goes in its own connection's company.

The type, status and location must be ones that company uses, the same rule as **New** on the asset list.

---

## The Asset column and the Virtual machine tab

The Servers table has an **Asset** column linking each VM to its asset (with its asset tag, and *Retired* when it has been).

![The Asset column on the Servers page](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/607-asset-column.png)

The asset gets a **Virtual machine** tab: where the VM came from, its power state, host, cluster, CPUs, memory, storage, address, guest OS and when it was last synced. These are **read live from the source**, never copied onto the asset, so they are always what the hypervisor said last. **Open in Servers** finds the VM on the Servers page; **Unlink** ends the link and leaves the asset as it is.

![The Virtual machine tab on an asset](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/607-asset-vm-tab.png)

The asset's **History** records when it was linked or unlinked, and by whom.

---

## When a VM goes

When a VM is deleted, its source stops reporting it: vCenter, Proxmox and Cloud Director drop it at the next sync, and Hyper-V marks it *not seen*. If its asset is still live:

- **The asset says so**, with **Retire** and **Unlink**:

  ![An asset whose VM has gone, offering Retire](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/607-asset-gone-notice.png)

- **The Servers page says how many** such assets there are. **Review** lists them, so you can tick several and retire them together:

  ![The list of assets whose virtual machine has gone](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/607-gone-list.png)

**Retire** moves the asset into a status ticked **Retired** (Settings → Asset statuses - see [Retired assets](Assets#retired-assets-450)), with a reason you can change:

![The Retire dialog](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/607-retire-dialog.png)

If no status is ticked Retired yet, the dialog says where to tick one.

**Nothing is ever retired for you.** A VM can vanish for reasons that do not mean the server has gone - it was moved to another host or cluster, or rebuilt under the same name - so FreeITSM offers, and you decide. A retired asset keeps its link, as the record of which VM it was, and leaves the list.

A connection that was **removed** (a Proxmox server taken out of Settings, for example) is not treated as every VM on it having gone: those assets just say the connection has been removed.

---

## Doing it after every sync

**Assets → Settings → Virtual machines** can make every new VM an asset for you after each sync - **Sync hypervisors**, the Proxmox and Cloud Director schedules, and each Hyper-V report.

![The Virtual machines settings](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/607-settings.png)

| Setting | Default | What it does |
|---|---|---|
| **After each sync, make every new virtual machine an asset** | Off | Every VM that is not an asset yet becomes one, or is linked to the asset that already has its name - the same rules as the dialog. |
| **Company** | - | Where assets for vCenter, Proxmox and Cloud Director VMs go (shown only with several companies). |
| **Asset type** | - | Needed while the setting is on. |
| **Status** | none | Optional. |

What it did is added to that sync's message - for example *Virtual machines: 3 new asset(s) created, 1 linked to existing assets.* It never retires anything. Changing this tab needs the **Virtual machines** permission (System → Roles), part of Asset management settings.

---

## Why it works this way

The decisions behind this feature, with the options considered, are on the developer page: [Design decisions](VM-Assets-Developer-Guide#design-decisions).

## Related

- [Assets](Assets) - the Servers tab
- [Proxmox VE](Proxmox-VE) · [VMware Cloud Director](VMware-Cloud-Director) · [Hyper-V discovery](Hyper-V-Discovery)
- [Retired assets](Assets#retired-assets-450)
- [VM assets - Developer Guide](VM-Assets-Developer-Guide)
