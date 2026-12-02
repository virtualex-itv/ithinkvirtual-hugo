{
  "title": "Patching vSphere 8 and Aria 8.18 - Part 3: Aria Operations and Operations for Logs 8.18.8",
  "date": "2026-12-01T08:15:00-05:00",
  "lastmod": "2026-12-01T08:15:00-05:00",
  "slug": "vsphere-8-aria-818-patching-part-3-operations-logs",
  "url": "/posts/vsphere-8-aria-818-patching-part-3-operations-logs/",
  "draft": false,
  "description": "Upgrading Aria Operations and Aria Operations for Logs from 8.18.7 to 8.18.8 with Aria Suite Lifecycle 8.18 Patch 10.",
  "featured_image": "operations-logs-8188.png",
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
    "Aria Operations",
    "Aria Operations for Logs",
    "Patching",
    "homelab"
  ],
  "years": [
    "2026"
  ],
  "aliases": [],
  "comments": []
}

[Part 2](/posts/vsphere-8-aria-818-patching-part-2-vidm-suite-lifecycle/) left Aria Suite Lifecycle on 8.18 Patch 10, and that's the release that adds support for Aria Operations 8.18.8 and Aria Operations for Logs 8.18.8.  Both are maintenance releases that fix security and functionality issues, and both go through Suite Lifecycle.

<aside class="tested-on"><strong>Tested on</strong><dl><div><dt>Environment</dt><dd>vSphere 8 home lab</dd></div><div><dt>Covers</dt><dd>Aria Operations 8.18.7 to 8.18.8, Aria Operations for Logs 8.18.7 to 8.18.8</dd></div></dl></aside>

## Aria Operations 8.18.8

### Before you start

**This release can't move to VCF 9.1.1 or earlier.**  The [8.18.8 release notes](https://techdocs.broadcom.com/us/en/vmware-cis/aria/aria-operations/8-18/vmware-aria-operations-8188-release-notes.html) state that an upgrade from 8.18.8 to VCF 9.0.0.0, 9.0.1.0, 9.0.2.0, 9.1.0.0, or 9.1.1.0 is not permitted.  The [series overview](/posts/vsphere-8-aria-818-patching-series-overview/) covers the back-in-time background and VCF 9.1.2.0.  If that matters to you, check the [Product Interoperability Matrix](https://interopmatrix.broadcom.com/) before you upgrade.  This lab isn't going to VCF 9, so I'm going ahead.

<aside class="info-block"><p><strong>Customized default content gets overwritten.</strong>  The upgrade resets out-of-the-box content, so changes to default alert definitions, symptom definitions, recommendations, policies, views, dashboards, widgets, and reports are lost.  Clone or back them up first.</p></aside>

**Snapshot every node.**  The release notes make a snapshot of each node in the cluster mandatory before the update, and say to delete it once the update is complete to avoid performance degradation.  The upgrade wizard in Suite Lifecycle has a Snapshot step, so I let it take the snapshot.

**Run the Pre-Upgrade Assessment Tool.**  Broadcom recommends it before every upgrade, and the 8.18.8 build is 25910891.  [KB 369264](https://knowledge.broadcom.com/external/article?articleNumber=369264) covers installing it by hand as a PAK.  When you upgrade Aria Operations through Suite Lifecycle, the upgrade wizard has an APUAT step with a **Run Assessment** button instead, and I ran it there.  The tool's binary is [bundled with Suite Lifecycle](https://techdocs.broadcom.com/us/en/vmware-cis/aria/aria-suite-lifecycle/8-18/vmware-aria-suite-lifecycle-installation-upgrade-and-management-8-18/upgrading-product-versions-in-the-lifecycle-operations-service/upgrade-a-vrealize-suite-product/upgrade-vrealize-operations-manager.html), in `/data/lcmcontents/` on the appliance by default.

The rest of the upgrade notes:

- The Photon OS disk (`/dev/sda`, hard disk 1) is expected to be 20 GB.  See [KB 75298](https://kb.vmware.com/s/article/75298).
- Some management packs need a JDK11-compatible version.  Check with the vendor.
- Nodes on VMs set to the `US/Pacific-New` timezone can fail the upgrade.  Change them to `America/Los_Angeles` first.

<aside class="info-block"><p>The 8.18.8 upgrade can fail in disconnected environments.  It doesn't download anything extra, but it enables a new online repository, and that step fails without internet access.  The release notes point to <a href="https://knowledge.broadcom.com/external/article?articleNumber=444860">KB 444860</a> for the workaround, but that KB says the issue is resolved in 8.18.8 and to upgrade directly to it, so the two Broadcom sources disagree.</p></aside>

### The upgrade

I'm upgrading both products through Suite Lifecycle.  The upgrade PAK is build 25886215, and it carries the OS, vApp, and cloud appliance upgrade files, so the cloud proxy is upgraded with it.  There's also a cloud-proxy-only PAK, build 25886217.  The files in my folder were named `vRealize_Operations_Manager_Only_CP-8.14.x-to-8.18.8.25886215.pak` and `vRealize_Operations_Manager_With_CP-8.14.x-to-8.18.8.25886215.pak`, and I mapped both.  Both file names carry 25886215, even though the release notes list the cloud-proxy-only PAK as 25886217.

Both upgrade files have to be mapped in Suite Lifecycle before the wizard will offer them.  This is from Broadcom's [Configure product binaries](https://techdocs.broadcom.com/us/en/vmware-cis/aria/aria-suite-lifecycle/8-18/vmware-aria-suite-lifecycle-installation-upgrade-and-management-8-18/configuring-vmware-aria-suite-lifecycle/configure-settings/working-with-product-support/configure-product-binaries.html) page.

1. Copy the Aria Operations upgrade PAK and the Aria Operations for Logs upgrade file to the Suite Lifecycle appliance or to a hosted NFS share.
2. From the **My Services** dashboard, click **Lifecycle Operations**.
3. Click **Settings**, then **Binary Mapping** > **Product Binaries**.
4. Click **Add Binaries** and select the location type.  **Local** maps to a copy on the Suite Lifecycle appliance, and **NFS** maps to a share in the `<nfs-host>:/path/to/folder` format.
5. Enter the location in **Base Location** and click **Discover**.
6. Select the binary in the **Product Binary** list and click **Add**.

I mapped everything from an NFS share on my NAS, so I selected **NFS**.  Discover found six binaries in my folder, and I selected the two Aria Operations upgrade PAKs.

![Add Product Binary with NFS selected and the two Aria Operations upgrade PAKs checked](ops-binary-mapping.png)

I mapped the Aria Operations for Logs upgrade the same way.  Logs has one upgrade file, `VMware-vRealize-Log-Insight-8.18.8-25903973.pak`.

![Add Product Binary with the Aria Operations for Logs upgrade PAK checked](logs-binary-mapping.png)

The steps are from Broadcom's [Upgrade VMware Aria Operations](https://techdocs.broadcom.com/us/en/vmware-cis/aria/aria-suite-lifecycle/8-18/vmware-aria-suite-lifecycle-installation-upgrade-and-management-8-18/upgrading-product-versions-in-the-lifecycle-operations-service/upgrade-a-vrealize-suite-product/upgrade-vrealize-operations-manager.html) page for Suite Lifecycle 8.18, and the wizard I got has five steps: Select Version, APUAT, Snapshot, Precheck, and Upgrade Summary.

1. On the **Lifecycle Operations** page, open the environment, select the Aria Operations tab, and click **Upgrade**.
2. In **Select Version**, pick the product version.  The compatibility matrix shows the new, compatible, and incompatible versions.
3. In **APUAT**, click **Run Assessment**, then view or download the report.
4. In **Snapshot**, choose whether to take a product snapshot, and whether to retain it.
5. In **Precheck**, click **Run Precheck**.  Download the report to see the checks and their status.  The pre-check has to be run to upgrade, and it can be re-run after you fix what it finds.
6. Review the **Upgrade Summary** and click **Submit**.

I picked 8.18.8 as the product version, and the **Repository URL** field listed the upgrade PAKs I'd mapped.

![The Select Version step with 8.18.8 selected](ops-upgrade-select-version.png)

The assessment ran from the APUAT step.  Its Content Validation Report counts what the upgrade affects: 6 of my 149 dashboards and 6 of 6 management packs, and nothing among reports, alerts, super metrics, standalone views, standalone symptoms, heat maps, config XMLs, or dynamic groups.  The six dashboards are listed with the views and widgets that use the affected metrics.

![The Content Validation Report from the APUAT step](ops-apuat-report.png)

On the Snapshot step I left **Take product snapshot** checked and **Retain product snapshot taken** unchecked.

![The Snapshot step with Take product snapshot checked](ops-snapshot-step.png)

The precheck ran 37 checks, with 36 passed and one warning, on whether the number of resources per node meets the sizing requirements.  The wizard still reported that all validations passed for the environment.

![The precheck results, 36 passed and one warning](ops-precheck-result.png)

I continued to the next step and clicked **Submit**.  The request's first stages configure the cluster's online and offline state, shut down the guest OS, create the node snapshot, and power on the VM.

![The upgrade request in progress](ops-upgrade-request.png)

The request finished successfully.  Stage 9 is `deleteNodeSnapshot`, so Suite Lifecycle removed the node snapshot itself, and the last stage updated the product inventory.

![The finished upgrade request](lcm-ops-request-complete.png)

If the Aria Operations OS administrator password has expired, the pre-check fails at check-in.  The page says to change the password in Suite Lifecycle, or in Aria Operations followed by an inventory sync, and then run the pre-check again.

### Verify

I checked the Aria Operations Administration page first.  The cluster is online, the node reports 8.18.8.25886214, and every adapter instance is receiving data.

![System Status in Aria Operations Administration](ops-system-status.png)

The cloud proxy upgraded along with the cluster.  It shows Healthy, an upgrade status of Complete, and version 8.18.8.25886217.

![The cloud proxy on 8.18.8](ops-cloud-proxy.png)

### Mitigate CVE-2026-119618

8.18.8 isn't the end of the Operations work.  [VMSA-2026-0010](https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39625) covers CVE-2026-119618, a Critical 9.8 remote code execution flaw in Apache HTTP Server's mod_http2, and lists Aria Operations 8.18.x as affected with the patch still pending.  The workaround in [KB 463005](https://knowledge.broadcom.com/external/article/463005) disables HTTP/2 on every analytic node.  Cloud proxies aren't affected.

Order matters here.  Every upgrade replaces the Apache configuration and turns HTTP/2 back on, so the workaround goes on after the upgrade to 8.18.8, not before, and it has to be repeated after each later upgrade until a release ships with the fixed Apache.

The KB offers a script, `cve-2026-119618-v2.sh`, which connects to every node over SSH, one node at a time, so it can run from any host that can reach them.

1. In the Admin UI at `https://<primary-node>/admin`, enable SSH on all nodes.
2. Copy the script from the KB to a host that can reach every node.  I used `/root` on the primary node and logged in as root.
3. Check the cluster.  The script asks for the root password, then reports each node.

```bash
bash /root/cve-2026-119618-v2.sh --check --node <primary-node>
```

4. If any node shows `AFFECTED`, apply the workaround and type `yes` to confirm.

```bash
bash /root/cve-2026-119618-v2.sh --apply --node <primary-node>
```

On each node, the script backs up the configuration, makes the change, runs `httpd -t`, restarts Apache, and checks that HTTP/2 is no longer offered.  Every node's **RESULT** should read `workaround applied`.  The same script with `--revert` undoes it.

My check came back `AFFECTED`, with HTTP/2 on and `h2` negotiated.

![The script check reporting AFFECTED](ops-cve-check.png)

After I applied the workaround, the node reported `workaround applied`, with HTTP/2 off and `http/1.1` negotiated.  The script's status is `MITIGATED` and `CVE FIX` still reads `no`, which fits the advisory, since the patch is still pending.

![The script apply reporting workaround applied](ops-cve-apply.png)

<aside class="info-block"><p>The script's output lists the node as 8.18.6, but I confirmed 8.18.8.25886214 on the Administration page after the upgrade.  The script prints that line for display only.  It decides whether a node is affected from the Apache version.</p></aside>

The KB notes that collectors, agents, and the API aren't affected by the change, but the UI may feel slower.

I didn't have a snapshot to clean up afterward, because Suite Lifecycle deleted it in Stage 9 of the upgrade request.

## Aria Operations for Logs 8.18.8

### Before you start

The [Operations for Logs 8.18.8 release notes](https://techdocs.broadcom.com/us/en/vmware-cis/aria/aria-operations-for-logs/8-18/vmware-aria-operations-for-logs-8188-release-notes.html) allow the upgrade to 8.18.8 from version 8.16, and list these upgrade notes.  I'm upgrading through Suite Lifecycle, not manually from the command line, so the manual-upgrade note is background for me:

- Upgrade from the primary node's FQDN.  The Integrated Load Balancer IP address isn't supported for upgrades.
- For a manual upgrade from the command line, upgrade workers one at a time.  More than one at once fails the upgrade.
- The rolling upgrade enables secure authenticated mode for inter-node communication.  A manual upgrade doesn't.
- The VM's SSH fingerprint changes with every upgrade, so expect to accept a new one.

The 8.18.8 fixes include a Windows agent auto-upgrade failure, an out-of-memory crash during WCP log collection, and truststore corruption caused by malformed Cassandra certificate records.

My Logs deployment is a single node, so there are no workers to sequence.

### The upgrade

The steps are from Broadcom's [Upgrade VMware Aria Operations for Logs](https://techdocs.broadcom.com/us/en/vmware-cis/aria/aria-suite-lifecycle/8-18/vmware-aria-suite-lifecycle-installation-upgrade-and-management-8-18/upgrading-product-versions-in-the-lifecycle-operations-service/upgrade-a-vrealize-suite-product/upgrade-vrealize-log-insight.html) page for Suite Lifecycle 8.18.

1. On the **Lifecycle Operations** page, click **Manage Environments**.
2. Open the vertical ellipsis on the Aria Operations for Logs product and select **Upgrade**.  The compatibility matrix shows the new, compatible, and incompatible versions.
3. In **Product details**, select the repository type, either **VMware Aria Suite Lifecycle Repository** or **Repository URL**.  The Logs upgrade file is the one mapped above.
4. Click **Next**, then **Run Pre-Check**, and download the report.  **Re-Run Pre Check** is there if you need it.

The wizard I got for Logs has four steps, Select Version, Snapshot, Precheck, and Upgrade Summary.  There's no APUAT step.  On Select Version I chose the Suite Lifecycle repository and 8.18.8.

![The Select Version step for Aria Operations for Logs](logs-upgrade-select-version.png)

On the Snapshot step I left **Take product snapshot** checked and **Retain product snapshot taken** unchecked, the same as for Operations.

![The Snapshot step with Take product snapshot checked](logs-snapshot-step.png)

The pre-check passed six checks and raised one TLS warning, and I continued to the summary.

![The pre-check result](logs-precheck-result.png)

The Upgrade Summary showed version 8.18.8 from the VMware Aria Suite Lifecycle Repository, with Take Product Snapshot true, Auto revert false, and Retain Product Snapshot false.  I clicked **Submit**.

![The Upgrade Summary](logs-upgrade-summary.png)

The request started with a guest OS shutdown, then created the node snapshot, powered the VM back on, and ran a Logs health check.

![The Logs upgrade request in progress](logs-upgrade-request.png)

The request finished successfully.  Stage 7 is `deleteNodeSnapshot`, so Suite Lifecycle removed the node snapshot here too.

![The finished Logs upgrade request](logs-request-complete.png)

### Verify

The About dialog in Aria Operations for Logs reports version 8.18.8-25903973.

![The About dialog on 8.18.8](logs-about-8188.png)

Logs isn't collecting from anything in my lab yet, so the version is the only check I ran on it.

## Wrapping up

Aria Operations is on 8.18.8 build 25886214, with its cloud proxy on 8.18.8.25886217, and Aria Operations for Logs is on 8.18.8 build 25903973.  Both upgrades ran through Suite Lifecycle, which took a node snapshot before each one and deleted it when the upgrade finished.

The CVE-2026-119618 workaround is in place on Operations, with HTTP/2 off, but it's a mitigation and not a fix.  The patch is still pending, and the next Operations upgrade turns HTTP/2 back on, so the script gets another run after it.

Next is [Part 4](/posts/vsphere-8-aria-818-patching-part-4-automation/), Aria Automation 8.18.8.

-virtualex-
