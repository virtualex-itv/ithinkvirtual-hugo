{
  "title": "Patching vSphere 8 and Aria 8.18 - Part 1: vCenter and ESXi 8.0 Update 3m",
  "date": "2026-12-01T08:05:00-05:00",
  "lastmod": "2026-12-01T08:05:00-05:00",
  "slug": "vsphere-8-aria-818-patching-part-1-vcenter-esxi",
  "url": "/posts/vsphere-8-aria-818-patching-part-1-vcenter-esxi/",
  "draft": false,
  "description": "Patching vCenter and the ESXi hosts to 8.0 Update 3m for VMSA-2026-0009 and VMSA-2026-0011, using the VAMI and vSphere Lifecycle Manager images.",
  "featured_image": "vcenter-esxi-u3m.png",
  "categories": [
    "Home Lab",
    "How-To's",
    "Virtualization",
    "vSphere"
  ],
  "tags": [
    "vSphere",
    "VMware",
    "vCenter",
    "ESXi",
    "vLCM",
    "Security",
    "CVE",
    "Patching",
    "homelab"
  ],
  "years": [
    "2026"
  ],
  "aliases": [],
  "comments": []
}

Part 1 of my [vSphere 8 and Aria 8.18 patching series](/posts/vsphere-8-aria-818-patching-series-overview/) starts with vSphere itself, because 8.0 Update 3m is the fix for the Critical vCenter and ESXi CVEs in VMSA-2026-0011.  vCenter goes first, then the hosts.

<aside class="tested-on"><strong>Tested on</strong><dl><div><dt>Environment</dt><dd>vSphere 8 home lab</dd></div><div><dt>Covers</dt><dd>vCenter 8.0 Update 3m (25934264), ESXi 8.0 Update 3m (25926933)</dd></div></dl></aside>

## vCenter 8.0 Update 3m

### What's in it

[vCenter 8.0 Update 3m](https://techdocs.broadcom.com/us/en/vmware-cis/vsphere/vsphere/8-0/release-notes/vcenter-server-update-and-patch-release-notes/vsphere-vcenter-server-80u3m-release-notes.html) resolves CVE-2026-123890, covered in [VMSA-2026-0009](https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39495).  [VMSA-2026-0011](https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39626), published on November 24th, also lists 8.0 Update 3m as the fixed version for CVE-2026-123903 through CVE-2026-123909.  The worst of them is CVE-2026-123903, a Critical 9.8 authentication bypass in the VMware Directory Service, and none of the seven has a workaround.  It also brings:

- A per-VM alarm for Secure Boot-enabled, powered-on VMs with an out-of-date NULL Platform Key, ahead of the Microsoft 2011 Secure Boot certificate expirations in [KB 423893](https://knowledge.broadcom.com/external/article/423893).  The alarm only fires once both vCenter and the ESX host are on 8.0 Update 3m.
- A **vCenter Session Health** metric in the VAMI that alerts when API sessions reach a threshold, 90% by default, before the vSphere Client and API endpoints stop responding.
- Updated timezone data, and open-source packages updated to confirm eMudhra certificates are no longer in use.

A few resolved issues are worth knowing about.  vCenter file-based backups now name their directory `backup_<hostname>_<YYYYMMDD-HHMM>`, which fixes intermittent failures when several vCenter instances back up to the same location, and backups to an OpenSSH 9.9 SFTP server with `PerSourcePenalties` enabled work again.  vSphere Lifecycle Manager no longer sends so much depot metadata that it exhausts host memory during scans and remediation ([KB 449182](https://knowledge.broadcom.com/external/article/449182)).

<aside class="info-block"><p>If you run the Update Manager Download Service, vCenter 8.0 Update 3m removes the deprecated <code>hostupdate.vmware.com</code> URLs from its configuration.  The new depots are on <code>dl.broadcom.com</code> and need an entitlement token, which <code>vmware-umds -S --add-entitlement-token &lt;tokenID&gt;</code> configures.  See <a href="https://knowledge.broadcom.com/external/article/390123">KB 390123</a>.</p></aside>

### The download

The patch is on the Broadcom Support Portal, [patch 16137](https://support.broadcom.com/web/ecx/solutiondetails?patchId=16137).

| | |
| --- | --- |
| File | `VMware-vCenter-Server-Appliance-8.0.3.01200-25934264-patch-FP.iso` |
| Build | 25934264 |
| Size | 8470 MB |
| SHA256 | `0666cff51ee265616022f1bb99f8b9c495caf626dfe2602cf7ddb8a33e7c8c0c` |

### Patching vCenter

I patched vCenter from the VAMI with the ISO, following Broadcom's [Check for and Stage Patches to the vCenter Server Appliance](https://techdocs.broadcom.com/us/en/vmware-cis/vsphere/vsphere/8-0/vcenter-upgrade/patching-and-updating-vcenter-server/patching-the-vcenter-server-appliance/patching-the-vcenter-server-applaince-by-using-the-vami/stage-patches-to-the-vcenter-server-appliance.html) and [Install vCenter Server Patches](https://techdocs.broadcom.com/us/en/vmware-cis/vsphere/vsphere/8-0/vcenter-upgrade/patching-and-updating-vcenter-server/patching-the-vcenter-server-appliance/patching-the-vcenter-server-applaince-by-using-the-vami/check-for-and-install-vcenter-server-appliance-patches.html).

My vCenter already runs a scheduled file-based backup every night, and the last one had completed the night before I patched.  I didn't take a VM snapshot or a manual backup on top of it.  The VAMI wizard says the update also creates its own LVM snapshot based backup of vCenter.

![The VAMI Backup page showing the nightly scheduled backups completing](vami-backup-schedule.png)

With the ISO on the vSAN datastore, I attached it to the vCenter VM's CD/DVD drive from the ESXi Host Client.

![The vCenter VM in the ESXi Host Client with the 8.0 Update 3m patch ISO attached to its CD/DVD drive](hostclient-iso-attached.png)

Then, in the VAMI:

1. Log in as `root` and click **Update**.
2. Click **Check Updates** and select **Check CDROM**.
3. Review the update.  8.0.3.01200 showed up as a Critical fix that needs a reboot.
4. Click **Stage Only**.
5. Once it's staged, click **Install**.
6. Accept the EULA, confirm the backup on the **Backup vCenter Server** page, and click **Finish**.

![8.0.3.01200 found on the attached ISO in the VAMI](vami-update-available.png)

I always stage first in the VAMI, and only click **Install** once the update is staged.

![8.0.3.01200 staged and ready to install](vami-update-staged.png)

On the **Backup vCenter Server** page I ticked the confirmation and clicked **Finish**.

![The Backup vCenter Server step of the install wizard](vami-install-backup.png)

I didn't run the pre-update checks from the update list separately.

![The installation in progress](vami-install-progress.png)

The install finished cleanly.

![Installation Succeeded in the VAMI](vami-install-succeeded.png)

If staging fails, the VAMI shows **Resume**, which picks up where staging stopped once the problem is fixed.

### Verify

The appliance rebooted itself at the end of the install, so there was no **Reboot** to click under **Summary**.  When it came back, the VAMI **Summary** showed version 8.0.3.01200, build 25934264, with every health check Good.

![The VAMI Summary showing 8.0.3.01200 build 25934264](vami-summary-u3m.png)

<aside class="info-block"><p>I couldn't find the new vCenter Session Health metric anywhere after the update, in the VAMI or the vSphere Client.  The release notes don't say where it appears, and the Health Status on the Summary page still lists Overall Health, CPU, Memory, Database, Storage, and Swap.</p></aside>

## ESXi 8.0 Update 3m

### What's in it

[ESXi 8.0 Update 3m](https://techdocs.broadcom.com/us/en/vmware-cis/vsphere/vsphere/8-0/release-notes/esxi-update-and-patch-release-notes/vsphere-esxi-80u3m-release-notes.html) is build 25926933.  Its release notes list no CVE numbers, but [VMSA-2026-0011](https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39626) names ESXi80U3m-25926933 as the fix for seven ESXi 8.0 CVEs.  CVE-2026-123910 and CVE-2026-123911 are Critical 9.8 code execution flaws in the I/O filter service, reachable by anyone with network access to the host, and CVE-2026-123912 through CVE-2026-123916 are rated Important.  Neither image is live patchable, so every host needs maintenance mode and a reboot.

<aside class="info-block"><p>For a host that can't be patched right away, <a href="https://knowledge.broadcom.com/external/article/463535">KB 463535</a> has a workaround for CVE-2026-123910 and CVE-2026-123911.  It limits the ESXi firewall's <code>iofiltervp</code> ruleset, which covers port 9080, to the vCenter IP address.  The KB notes that vSAN traffic isn't affected.</p></aside>

Broadcom ships two images:

| Image | Build | Contents |
| --- | --- | --- |
| ESXi 8.0 U3m | 25926933 | Bug fix and security |
| ESXi 8.0 U3sm | 25926924 | Security only |

I took the full 8.0 U3m image.

The headline addition is the Capsule PK update, which updates the out-of-date NULL Platform Key on Secure Boot, vTPM-enabled Windows VMs during a guest reboot without interrupting TPM-based applications.  It needs VMware Tools 13.1.5 or 12.5.5, and the July 2026 Windows cumulative update or later installed before the Tools upgrade, except on Windows Server 2025 and Windows 11 25H2 and 24H2.  Windows Server 2016, Windows 10 22H2, and 1809 aren't supported yet.  The ESXi image carries VMware Tools 12.5.5.

VMware Tools has its own entry in VMSA-2026-0011.  CVE-2026-123918, a Moderate denial-of-service flaw in the VGAuth service, is fixed in VMware Tools 12.5.6 and 13.1.10, so the 12.5.5 in the U3m image doesn't cover it.

I added VMware Tools 13.1.10 to each image while I was editing them anyway.  The [13.1.10 release notes](https://techdocs.broadcom.com/us/en/vmware-cis/vsphere/tools/13-1-0/release-notes/vmware-tools-13110-release-notes.html) list it as build 25901045, released November 24th, and confirm it resolves CVE-2026-123918.

<aside class="info-block"><p>Since 8.0 Update 3, vSphere Lifecycle Manager downloads host updates from vCenter over HTTPS on port 9087.  If a firewall blocks 9087 between the hosts and vCenter, compliance checks can fail and vSphere HA might not start.</p></aside>

### The download

I imported the offline bundle rather than pulling from the online depot.  It's on the Broadcom Support Portal, [patch 16136](https://support.broadcom.com/web/ecx/solutiondetails?patchId=16136).  I have three clusters, each with its own image.  One has no vendor add-on.  The other two are single Dell PowerEdge hosts, an R720 and an R740, so their images carry Dell's add-on, and I downloaded the 8.0.3_A12 add-on for ESXi 8.0 Update 3, released October 12th.

| File | Size | SHA256 |
| --- | --- | --- |
| `VMware-ESXi-8.0U3m-25926933-depot.zip` | 983 MB | `8c321604f77ad07bb552b91a6483feb5d6e449d6cb76496ba63930435c9d5bd3` |
| `VMware-Tools-13.1.10-core-offline-depot-ESXi-all-25913442.zip` | 138 MB | |
| `Dell_Addon_8.0.3_A12.zip` | 11 MB | |

### Remediating the hosts

My clusters are managed with a vSphere Lifecycle Manager image, so the update is an image edit followed by a remediation.  The steps are from [Edit a vSphere Lifecycle Manager Image](https://techdocs.broadcom.com/us/en/vmware-cis/vsphere/vsphere/8-0/managing-host-and-cluster-lifecycle/using-images-to-install-and-update-esxi-hosts-and-clusters/switching-from-baselines-to-images/working-with-images/edit-image-specs.html) and [Remediate a Cluster Against a Single Image](https://techdocs.broadcom.com/us/en/vmware-cis/vsphere/vsphere/8-0/managing-host-and-cluster-lifecycle/using-images-to-install-and-update-esxi-hosts-and-clusters/remediating-a-cluster-or-a-standalone-host-against-a-single-image/remediate-a-cluster-managed-by-an-image.html).

First, all three zips go into the depot, following [Import Updates to the vSphere Lifecycle Manager Depot](https://techdocs.broadcom.com/us/en/vmware-cis/vsphere/vsphere/8-0/managing-host-and-cluster-lifecycle/working-with-vsphere-lifecycle-manager-depots/updating-the-vlcm-depot/import-updates-to-the-update-manager-repository.html).

1. In the vSphere Client, select **Menu** > **Lifecycle Manager**.
2. Select **Actions** > **Import Updates**.
3. Browse to the offline bundle and click **Import**.
4. Repeat for the VMware Tools 13.1.10 component and the Dell add-on.

![The Actions menu in vSphere Lifecycle Manager with Import Updates](esxi-import-menu.png)

I imported the ESXi depot first, which brought in both U3m and U3sm, then the Tools component and the Dell add-on.

![Importing the VMware Tools 13.1.10 offline depot](esxi-import-tools.png)

![Importing the Dell 8.0.3 A12 add-on](esxi-import-dell.png)

To update the image:

1. In the vSphere Client, go to the cluster, then **Updates** > **Hosts** > **Image**.
2. In the **Image** card, click **Edit**.
3. From the **ESXi Version** drop-down, select the 8.0 U3m base image.
4. For a cluster with a vendor add-on, click the pencil icon next to **Vendor Addon** and select the new version.
5. Click **Show details** next to **Components**, click **Add Components**, and select VMware Tools 13.1.10, which replaces the 12.5.5 in the base image.
6. Click **Validate** to check for missing dependencies and conflicting components.
7. Click **Save**.  Saving validates the image again, then runs a compliance check against it.

valimar has no vendor add-on, so its image is the U3m base, the Synology NFS plug-in, and Tools 13.1.10.

![The valimar image edit, valid, with U3m and Tools 13.1.10](esxi-image-valimar.png)

The add-on is where my two Dell clusters part ways.  Dell's [firmware catalog for its ESXi 8.x images](https://www.dell.com/support/kbdoc/en-us/000225273/firmware-catalog-for-dell-customized-vmware-esxi-8-x-images) pairs the 803-A12 add-on with the ESXi 8.0 Update 3k base image, and its list of supported PowerEdge models includes the R740 but not the R720.  The R740 cluster is on A12, the add-on Dell built on U3k, and the R720 stays on A10.

<aside class="info-block"><p>Dell's A12 landed in October, so it's worth checking for a newer add-on every time you patch, not just when you first build the image.</p></aside>

![The angmar image edit with the Dell 803-A10 add-on kept](esxi-image-angmar.png)

![The mordor image edit with the Dell 803-A12 add-on and the iDRAC Service Module](esxi-image-mordor.png)

To remediate:

1. In the **Image Compliance** card, click **Remediate All**.
2. In **Review Remediation Impact**, review the impact summary, the remediation settings, and the EULA.  **Export Impact Details** saves a copy.
3. Accept the EULA and click **Start remediation**.

I clicked **Remediate All** on each cluster.  Hosts are remediated one at a time by default, and a host in an incompatible compliance state is skipped.  The log in the **Image Compliance** card walks through a compliance check, DRS picking the host, maintenance mode, the image install, and the reboot.

![The angmar remediation log](esxi-remediation-angmar.png)

All three clusters remediated successfully.

![mordor, all hosts compliant after remediation](esxi-result-mordor.png)

![angmar, remediation completed successfully for the one host](esxi-result-angmar.png)

![valimar, remediation completed successfully for all three hosts](esxi-result-valimar.png)

### Verify

Compliance against the image is the first check.  For the build, the R740's Host Details card shows VMware ESXi 8.0.3, build 25926933, on the PowerEdge R740.

![The R740's Host Details showing VMware ESXi 8.0.3, build 25926933](esxi-host-details-r740.png)

## Wrapping up

vCenter is on 8.0 Update 3m, and all three clusters are on it too, so the fixes in [VMSA-2026-0011](https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39626) are in.  vCenter went through the VAMI with the ISO, and the hosts went through the vSphere Lifecycle Manager images, which also picked up VMware Tools 13.1.10 along the way.  Nothing failed.  The R720 remediated cleanly with its A10 add-on in place.

With vSphere done, the Aria stack is next.  [Part 2](/posts/vsphere-8-aria-818-patching-part-2-vidm-suite-lifecycle/) covers VMware Identity Manager and Aria Suite Lifecycle.

-virtualex-
