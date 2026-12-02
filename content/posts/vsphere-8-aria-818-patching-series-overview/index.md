{
  "title": "Patching vSphere 8 and Aria 8.18 - Series Overview and Plan",
  "date": "2026-12-01T08:00:00-05:00",
  "lastmod": "2026-12-01T08:00:00-05:00",
  "slug": "vsphere-8-aria-818-patching-series-overview",
  "url": "/posts/vsphere-8-aria-818-patching-series-overview/",
  "draft": false,
  "description": "The overview and plan for patching my vSphere 8 and Aria 8.18 lab to the November 2026 releases: vIDM 3.3.7 Patch 5, Aria Suite Lifecycle 8.18 Patch 10, Aria Operations, Operations for Logs, and Automation 8.18.8, vCenter 8.0 Update 3m, and ESXi 8.0 Update 3m.",
  "featured_image": "patching-overview.png",
  "categories": [
    "Home Lab",
    "How-To's",
    "Virtualization",
    "vSphere",
    "Aria"
  ],
  "tags": [
    "vSphere",
    "VMware",
    "Aria",
    "Aria Suite Lifecycle",
    "Aria Operations",
    "Aria Automation",
    "vIDM",
    "Patching",
    "homelab"
  ],
  "years": [
    "2026"
  ],
  "aliases": [],
  "comments": []
}

Broadcom shipped a round of updates on November 19th that touches nearly everything in my vSphere 8 lab: the Aria 8.18 stack, VMware Identity Manager, vCenter, and ESXi.  None of it is a single click, and two of the pieces have to land in the same maintenance window, so I'm running it as a short series in the order I'm patching.

## The series

- **[Part 1](/posts/vsphere-8-aria-818-patching-part-1-vcenter-esxi/):** vCenter 8.0 Update 3m and ESXi 8.0 Update 3m
- **[Part 2](/posts/vsphere-8-aria-818-patching-part-2-vidm-suite-lifecycle/):** VMware Identity Manager 3.3.7 Patch 5 and Aria Suite Lifecycle 8.18 Patch 10
- **[Part 3](/posts/vsphere-8-aria-818-patching-part-3-operations-logs/):** Aria Operations 8.18.8 and Aria Operations for Logs 8.18.8
- **[Part 4](/posts/vsphere-8-aria-818-patching-part-4-automation/):** Aria Automation 8.18.8

## What I'm targeting

| Component | Target | Source |
| --- | --- | --- |
| vCenter | 8.0 Update 3m (25934264) | [Release notes](https://techdocs.broadcom.com/us/en/vmware-cis/vsphere/vsphere/8-0/release-notes/vcenter-server-update-and-patch-release-notes/vsphere-vcenter-server-80u3m-release-notes.html) |
| ESXi | 8.0 Update 3m (25926933) | [Release notes](https://techdocs.broadcom.com/us/en/vmware-cis/vsphere/vsphere/8-0/release-notes/esxi-update-and-patch-release-notes/vsphere-esxi-80u3m-release-notes.html) |
| VMware Identity Manager | 3.3.7 Patch 5, VCOPS-66406 (25892792) | [KB 456519](https://knowledge.broadcom.com/external/article/456519) |
| Aria Suite Lifecycle | 8.18.0 Patch 10 (25910890) | [Release notes](https://techdocs.broadcom.com/us/en/vmware-cis/aria/aria-suite-lifecycle/8-18/release-notes/vmware-aria-suite-lifecycle-818-patch-10-release-notes.html) |
| Aria Operations | 8.18.8 (25886214) | [Release notes](https://techdocs.broadcom.com/us/en/vmware-cis/aria/aria-operations/8-18/vmware-aria-operations-8188-release-notes.html) |
| Aria Operations for Logs | 8.18.8 (25903973) | [Release notes](https://techdocs.broadcom.com/us/en/vmware-cis/aria/aria-operations-for-logs/8-18/vmware-aria-operations-for-logs-8188-release-notes.html) |
| Aria Automation | 8.18.8 (25893272) | [KB 458246](https://knowledge.broadcom.com/external/article/458246) |

## Where I'm starting from

| Component | Current |
| --- | --- |
| vCenter | 8.0 Update 3k (25600417) |
| ESXi | 8.0 Update 3k (25595708) |
| VMware Identity Manager | 3.3.7 with CSP-102547, single node |
| Aria Suite Lifecycle | 8.18.0 Patch 9 (24029603) |
| Aria Operations | 8.18.7 (25423534) |
| Aria Operations for Logs | 8.18.7 (25423541) |
| Aria Automation | 8.18.1 (24282366), six patches installed, the latest 25428648 |

## The order, and why

vSphere goes first.  [VMSA-2026-0011](https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39626) makes 8.0 Update 3m the fix for a Critical authentication bypass in vCenter that has no workaround, and for two Critical code execution flaws in ESXi, so that's where I'm starting.

The Aria parts come after, and the first two of those go together.  [KB 456519](https://knowledge.broadcom.com/external/article/456519) requires VMware Identity Manager and Aria Suite Lifecycle to be patched in sequence within the same maintenance window, vIDM first, and vIDM services aren't operational until Suite Lifecycle 8.18 Patch 10 is also applied.  The [Patch 10 release notes](https://techdocs.broadcom.com/us/en/vmware-cis/aria/aria-suite-lifecycle/8-18/release-notes/vmware-aria-suite-lifecycle-818-patch-10-release-notes.html) say the same thing from the other side: if vIDM is managed by Suite Lifecycle, install the vIDM patch first.

Patch 10 is also what brings support for Aria Operations 8.18.8 and Aria Operations for Logs 8.18.8, so those come next, in Part 3.  Aria Automation 8.18.8 gets its own post because Broadcom calls it an upgrade, not a patch, with a move to Photon OS 5 and Kubernetes 1.34, plus a command to run on the appliance before Suite Lifecycle touches it.

## Things to know before starting

**Aria Operations 8.18.8 can't be upgraded to VCF 9.1.1 or earlier.**  The [Operations 8.18.8 release notes](https://techdocs.broadcom.com/us/en/vmware-cis/aria/aria-operations/8-18/vmware-aria-operations-8188-release-notes.html) state that an upgrade from 8.18.8 to VCF 9.0.0.0, 9.0.1.0, 9.0.2.0, 9.1.0.0, or 9.1.1.0 is not permitted, and they don't give the reason.  Broadcom explains a similar restriction on 8.18.7 in [KB 455088](https://knowledge.broadcom.com/external/article/455088): its Photon OS packages are newer than those in VCF Operations before 9.1.1.0, which causes back-in-time issues.  [VCF 9.1.2.0](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/release-notes/vmware-cloud-foundation-9-1-2-0-release-notes.html) shipped on November 24th, after 8.18.8, and the 8.18.8 release notes don't mention it either way.  The versions Suite Lifecycle Patch 10 lists for the upgrade to VCF Operations 9.0.x are Aria Operations 8.18 through 8.18.5.  If moving this stack to VCF 9 is on your roadmap, check the [Product Interoperability Matrix](https://interopmatrix.broadcom.com/) before you take 8.18.8.  I'm not taking this lab to VCF 9, so it doesn't change anything for me.

**VMware Identity Manager stays on 3.3.7.**  Patch 10 keeps vIDM under Suite Lifecycle management, and there is no upgrade path for vIDM to VCF 9.0.x.

**The Aria Operations upgrade resets out-of-the-box content.**  Changes made to default alert definitions, symptoms, recommendations, policies, views, dashboards, widgets, and reports are overwritten, so clone or back them up first.

**Two advisories make the vSphere half urgent.**  vCenter 8.0 Update 3m resolves CVE-2026-123890, covered in [VMSA-2026-0009](https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39495).  Five days after the patches shipped, [VMSA-2026-0011](https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39626) named 8.0 Update 3m as the fixed version for seven more vCenter CVEs, including CVE-2026-123903, a Critical 9.8 authentication bypass in the VMware Directory Service.  The same advisory names ESXi 8.0 Update 3m as the fix for seven ESXi CVEs, including CVE-2026-123910 and CVE-2026-123911, both Critical 9.8 code execution flaws in the I/O filter service.  The ESXi 8.0 Update 3m release notes don't list any CVEs, so the advisory is where to look.  Neither ESXi image is live patchable, so every host needs a reboot.

**Aria Operations 8.18.8 doesn't fix everything.**  [VMSA-2026-0010](https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39625) covers CVE-2026-119618, a Critical 9.8 remote code execution flaw in Apache HTTP Server's mod_http2.  It lists Aria Operations 8.18.x as affected with the patch still pending, so 8.18.8 needs the workaround in [KB 463005](https://knowledge.broadcom.com/external/article/463005), which I cover in [Part 3](/posts/vsphere-8-aria-818-patching-part-3-operations-logs/).

Aria Operations and Operations for Logs 8.18.8 fix other security vulnerabilities too, and their release notes link a spreadsheet of the fixed CVEs.  The vIDM patch has its own list attached to KB 456519.

**Snapshots differ by product.**  vIDM and Suite Lifecycle get non-memory snapshots that are kept until the environment is fully working.  Aria Operations needs a snapshot of every node, deleted once the update is complete.  Aria Automation snapshots need memory off and quiescing on.

## Downloads

Everything comes from the Broadcom Support Portal.

- `VMware-vCenter-Server-Appliance-8.0.3.01200-25934264-patch-FP.iso`
- `VMware-ESXi-8.0U3m-25926933-depot.zip`
- The Dell add-on for ESXi 8.0 Update 3, version 8.0.3_A12, released October 12th
- VMware Tools 13.1.10 component for vSphere Lifecycle Manager
- VMware Identity Manager 3.3.7 Patch 5: the patch zip, plus the updated vIDM OVA for Suite Lifecycle's binary mapping
- Aria Suite Lifecycle 8.18 Patch 10, plus the `prep-for-upgrade-lcm.sh` script attached to KB 456519
- Aria Operations 8.18.8 upgrade PAK, and the 8.18.8 Pre-Upgrade Assessment Tool
- The `cve-2026-119618-v2.sh` script attached to KB 463005
- Aria Operations for Logs 8.18.8 upgrade file
- Aria Automation 8.18.8 upgrade ISO

-virtualex-
