{
  "title": "Patching vSphere 8 and Aria 8.18 - Part 4: Aria Automation 8.18.8",
  "date": "2026-12-01T08:20:00-05:00",
  "lastmod": "2026-12-01T08:20:00-05:00",
  "slug": "vsphere-8-aria-818-patching-part-4-automation",
  "url": "/posts/vsphere-8-aria-818-patching-part-4-automation/",
  "draft": false,
  "description": "Upgrading Aria Automation to the 8.18.8 cumulative update with Aria Suite Lifecycle, including the upgrade utility fix from KB 458246.",
  "featured_image": "automation-8188.png",
  "categories": [
    "Home Lab",
    "How-To's",
    "Virtualization",
    "vSphere",
    "Aria"
  ],
  "tags": [
    "VMware",
    "Aria",
    "Aria Suite Lifecycle",
    "Aria Automation",
    "Patching",
    "homelab"
  ],
  "years": [
    "2026"
  ],
  "aliases": [],
  "comments": []
}

[Part 3](/posts/vsphere-8-aria-818-patching-part-3-operations-logs/) finished the Aria Operations side.  Aria Automation gets its own post, because [KB 458246](https://knowledge.broadcom.com/external/article/458246) describes 8.18.8 as a cumulative update that's an upgrade, not a patch release.  It moves the appliance's base OS to Photon OS 5 and its built-in Kubernetes cluster to 1.34, and it includes all fixes from updates 1 through 5.

<aside class="tested-on"><strong>Tested on</strong><dl><div><dt>Environment</dt><dd>vSphere 8 home lab</dd></div><div><dt>Covers</dt><dd>Aria Automation 8.18.8 through Aria Suite Lifecycle 8.18 Patch 10</dd></div></dl></aside>

## What's in 8.18.8

The list of fixes in the KB is long.  Some of them:

- It removes the legacy proxy-service profile directories, so later upgrades to 9.1 and newer go smoothly.
- It fixes extended upgrade times on appliances with long uptimes ([KB 444851](https://knowledge.broadcom.com/external/article/444851)).
- It fixes the internal K3S TLS certificate chain growing with repeated pod restarts.
- It changes the default retention for ABX action run history to 7 days.
- It enforces authentication on the blueprint provider callback API endpoint.

## Before you start

Back up every Automation appliance.  For snapshots, turn off in-memory snapshots and turn on quiescing.  With more than one node, start the snapshots of the second and third nodes no more than 40 seconds after the first.  If they don't all quiesce in that window, `journalctl --identifier=vmtoolsd` shows `Freeze synchronization failed` and `Sync failed, making inconsistent snapshot`.

Verify the integrity of the downloaded upgrade file.  [KB 387116](https://knowledge.broadcom.com/external/article/387116) covers how.

My Automation appliance is a single node, so the 40-second window doesn't apply to me.  I checked `journalctl --identifier=vmtoolsd` on it, and the most recent freeze and thaw both completed.  I took a non-memory snapshot of it with quiescing on before I ran anything else.

![The vmtoolsd journal showing the freeze and thaw completing](automation-journal-freeze.png)

## Step 1: Patch the upgrade utility

Before Suite Lifecycle runs the upgrade, the KB patches the appliance's upgrade utility for SHA256 support.  Log in to an Automation appliance as `root` and run the `vracli cluster exec` command from **Step 2, Option A** of [KB 458246](https://knowledge.broadcom.com/external/article/458246).  The command is a base64-encoded script that `vracli cluster exec` runs on each node.  It patches `/opt/scripts/upgrade/upgrade_utils.sh` to verify upgrade signatures with SHA256, logs to `/var/log/vmware/prelude`, and prints `File patched OK!` when it's done, or a message saying the change was already applied.

On my appliance the command took the first branch of the script.  It printed `25228700`, one of the patches installed on the appliance, and then `Patch version greater or equal to P4. Nothing to apply!`, so there was nothing to patch.

![The KB command reporting that there was nothing to apply](automation-kb-command.png)

## Step 2: Map the upgrade ISO

The upgrade ISO has to be mapped in Suite Lifecycle before the wizard will offer it as the **VMware Aria Suite Lifecycle Repository**.  This is from Broadcom's [Configure product binaries](https://techdocs.broadcom.com/us/en/vmware-cis/aria/aria-suite-lifecycle/8-18/vmware-aria-suite-lifecycle-installation-upgrade-and-management-8-18/configuring-vmware-aria-suite-lifecycle/configure-settings/working-with-product-support/configure-product-binaries.html) page.

1. Copy the Aria Automation 8.18.8 upgrade ISO to the Suite Lifecycle appliance or to a hosted NFS share.
2. From the **My Services** dashboard, click **Lifecycle Operations**.
3. Click **Settings**, then **Binary Mapping** > **Product Binaries**.
4. Click **Add Binaries** and select the location type.  **Local** maps to a copy on the Suite Lifecycle appliance, and **NFS** maps to a share in the `<nfs-host>:/path/to/folder` format.
5. Enter the location in **Base Location** and click **Discover**.
6. Select the ISO in the **Product Binary** list and click **Add**.

I mapped it from the same NFS share on my NAS, so I selected **NFS**.  Discover found the same six binaries, and I selected `Prelude_VA-8.18.8.37785-25893272-updaterepo.iso`, the Aria Automation upgrade ISO.

![Add Product Binary with the Aria Automation upgrade ISO checked](automation-binary-mapping.png)

## Step 3: Upgrade through Suite Lifecycle

These steps are from the Suite Lifecycle 8.18 page, [Upgrade vRealize Automation 8.x or VMware Aria Automation by using VMware Aria Suite Lifecycle](https://techdocs.broadcom.com/us/en/vmware-cis/aria/aria-suite-lifecycle/8-18/vmware-aria-suite-lifecycle-installation-upgrade-and-management-8-18/upgrading-product-versions-in-the-lifecycle-operations-service/upgrade-vra-and-aria-automation-with-aria-suite-lifecycle.html).

1. On the **Lifecycle Operations** page, click **Manage Environments**.
2. Go to the Automation instance, click **View Details**, and click **Upgrade**.
3. Click **Trigger Inventory Sync** when prompted.  If the inventory is already current, click **Proceed Upgrade**.
4. Select 8.18.8 as the target version.
5. For **Repository Type**, select **VMware Aria Suite Lifecycle Repository** if the ISO is mapped, or **Repository URL** for a private upgrade repository.
6. Click **Pre-Check**.
7. Click **Next** and **Submit**.

The pre-check confirms root SSH is enabled, the target version is compatible, there's enough disk space on the root, data, and services log partitions, and the nodes have enough CPU and memory.  It also checks that the inventory has the vCenter details and the VM managed object reference for each node, because the upgrade takes its own snapshot.

Automation was on 8.18.1, build 24282366, before I started.

![The Aria Automation product page on 8.18.1](automation-before-upgrade.png)

The wizard for Automation has four steps, Select Version, Snapshot, Precheck, and Upgrade Summary.  On Select Version I chose the Suite Lifecycle repository and 8.18.8.

![The Select Version step for Aria Automation](automation-select-version.png)

The Snapshot step works differently from Operations and Logs.  **Take product snapshot** is checked and grayed out, so the upgrade always takes one, and **Retain product snapshot taken** was unchecked.  **Auto-revert** was checked, which reverts the upgrade immediately if it fails.

![The Snapshot step with Auto-revert checked](automation-snapshot-step.png)

Before the pre-check runs, the wizard shows a Manual Validations dialog about hardware requirements and asks you to confirm them.  I ticked the confirmation and ran the pre-check.

![The Manual Validations dialog](automation-manual-validations.png)

The pre-check ended with all 15 checks passed.

![The pre-check with all 15 checks passed](automation-precheck-passed.png)

The Upgrade Summary showed version 8.18.8 from the VMware Aria Suite Lifecycle Repository, with Take Product Snapshot true, Auto revert true, and Retain Product Snapshot false.  I clicked **Submit**.

![The Upgrade Summary](automation-upgrade-summary.png)

The **Request Details** page shows the progress.  On the appliance, this command prints the upgrade report once the upgrade is done.

```bash
vracli upgrade status --follow
```

The request has five stages.  It started with the node snapshot, taken with the VM's managed object ID, and then moved on to the Automation upgrade.

![The Automation upgrade request in progress](automation-upgrade-request.png)

The request finished successfully.  Stage 4 is `deleteNodeSnapshot`, so Suite Lifecycle removed the node snapshot itself, and the last stage updated the product inventory.

![The finished upgrade request](automation-request-complete.png)

The report on the appliance says `Upgraded`, with services restarted successfully, and lists the version going from 8.18.1.36791 to 8.18.8.37785.  It also lists the six patches that were on the appliance before.

![The upgrade report from vracli upgrade status](automation-upgrade-status.png)

## Verify

On an appliance, check the version.

```bash
vracli version
```

KB 458246 lists build 25893272, and that's what I got.  `vracli version patch` now reports `No patches installed.`

![vracli version showing build 25893272, and vracli version patch reporting no patches installed](automation-version-patch.png)

I didn't deploy anything from Automation afterward, so the version and the upgrade report are the only checks I ran.

## Wrapping up

Aria Automation went from 8.18.1 to 8.18.8, build 25893272, through Suite Lifecycle.  The KB's command had nothing to apply on my appliance, so the prep was my own snapshot and the freeze and thaw check in the vmtoolsd journal.  The ISO mapped from the same NFS share as the others, the pre-check passed all 15 checks, and the upgrade took its own node snapshot with Auto-revert on and deleted it in Stage 4, so that snapshot needed no cleanup.  The six patches that were installed on the appliance before are gone from `vracli version patch`, which now reports none.

Suite Lifecycle deleted the node snapshots it took for Operations, Logs, and Automation itself, but the snapshots I took by hand are still there.  That's the non-memory snapshots of the vIDM and Suite Lifecycle appliances from [Part 2](/posts/vsphere-8-aria-818-patching-part-2-vidm-suite-lifecycle/), and the non-memory, quiesced snapshot of the Automation appliance from this post.  Once the whole stack is confirmed working, delete any snapshots you took yourself.

That's the last part of the series, and the [overview](/posts/vsphere-8-aria-818-patching-series-overview/) links all four.

-virtualex-
