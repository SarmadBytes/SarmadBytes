<p align="center">
  <img src="./assets/banner.svg" alt="Sarmad Ahsan — OpenShift Consultant" width="100%"/>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/gotosarmadahsan"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Sarmad%20Ahsan-0A66C2?logo=linkedin&logoColor=white"/></a>
  <a href="./cv/Sarmad_Ahsan_CV.pdf"><img alt="CV" src="https://img.shields.io/badge/CV-PDF-1f3a5f"/></a>
  <a href="mailto:sarmadaliprince@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-contact-3fb6c6?logo=gmail&logoColor=white"/></a>
  <img alt="Location" src="https://img.shields.io/badge/Lahore%20·%20UTC%2B5-remote%20·%20KSA%20·%20UAE-555"/>
</p>

I design, run and fix **production Red Hat OpenShift** where downtime and audit findings are not an option. Most recently I was the resident OpenShift consultant on the platform of a **MENA tier-1 bank (PCI-DSS Level 1)** — segregated DC, DMZ and DR clusters. Before that I delivered OpenShift, ODF, Red Hat Virtualization, Keycloak and middleware platforms for banks, a national telecom operator and managed-service clients.

When the platform does not give me the answer, I build the tool — and I publish what I learn here.

> **Open to work (Dec 2026):** OpenShift consultant, architect and platform-engineering roles — fully remote (UTC+5), Saudi Arabia, UAE, or the UK with sponsorship. Full-time or contract. **Available immediately** → [LinkedIn](https://www.linkedin.com/in/gotosarmadahsan) · [CV](./cv/Sarmad_Ahsan_CV.pdf)

## How I can help
| You need | What I do |
|---|---|
| **A new or rebuilt cluster** | OpenShift 4.x and 5 on bare metal, vSphere or SNO — HA/DR design, install, hand-over runbooks |
| **Safe upgrades** | upgrade-path planning, operator-catalog checks, pre-checks and rollback plan |
| **Security & audit** | SCC / restricted-v2, RBAC + LDAP access reviews, NetworkPolicy segmentation, certificate lifecycle, PCI-DSS / SAMA evidence |
| **Many clusters** | Advanced Cluster Management and Quay sizing, GitOps with Argo CD |
| **Storage** | OpenShift Data Foundation (Ceph) — replacing NFS/SAN, capacity and S3 |
| **Apps & middleware on OpenShift** | Keycloak / Red Hat SSO, 3scale, AMQ, IBM Cloud Pak — platform-side deployment and troubleshooting |
| **AI on OpenShift** | OpenShift AI, NVIDIA GPU Operator + Node Feature Discovery, small models (NVIDIA Nemotron) on vLLM — building it now in my own lab |

## Proof, not slides
**Start here — day-2 tools from real production work** (each one read-only or dry-run first, tested in CI):

| If you need to… | Tool |
|---|---|
| Free disk on nodes hit by `DiskPressure` | [ocp-node-image-prune](https://github.com/SarmadBytes/ocp-node-image-prune) — CRI-O image prune across one or many clusters, before/after HTML report |
| Run a quarterly access review (PCI-DSS 7.x) | [openshift-rbac-auditor](https://github.com/SarmadBytes/openshift-rbac-auditor) — who has Edit/View in every project, LDAP aliases resolved, evidence kept |
| Find who really uses your ODF storage | [odf-storage-usage-report](https://github.com/SarmadBytes/odf-storage-usage-report) — real bytes used per PVC and project, near-full and resize lists |
| Show management months of capacity trend | [ocp-capacity-reporter](https://github.com/SarmadBytes/ocp-capacity-reporter) — Prometheus + API data to one HTML capacity report |
| Prove a firewall rule from every node | [ocp-node-connectivity-checker](https://github.com/SarmadBytes/ocp-node-connectivity-checker) — `oc debug` + curl from all nodes, one summary |
| Run OpenShift 5.0 on your Windows laptop | [openshift-local-crc-windows-install-guide](https://github.com/SarmadBytes/openshift-local-crc-windows-install-guide) — tested OpenShift Local (CRC) install on Windows 11 + Hyper-V: every command, real logs, CPU/RAM resize, fixes |
| Fix a known production problem fast | [openshift-field-notes](https://github.com/SarmadBytes/openshift-field-notes) — real incidents, root cause, exact fix |

**Other tools:** [warp-panel](https://github.com/SarmadBytes/warp-panel) — Windows panel for the official Cloudflare WARP client; gets WARP connected again on DPI-filtered networks (WireGuard via Cloudflare Karachi, full server test, auto-fix), plus an [Android guide](https://github.com/SarmadBytes/warp-panel/tree/main/phone) (WG Tunnel, 38.8 / 37.2 Mbps on a Lahore line).

<!-- PROJECTS:START -->
**Tools & field notes**

| Project | What it does | Stack | ★ | Updated |
|---|---|---|---|---|
| [openshift-local-crc-windows-install-guide](https://github.com/SarmadBytes/openshift-local-crc-windows-install-guide) | How to install Red Hat OpenShift Local (CRC) on Windows 11 with Hyper-V — tested step-by-step guide for OpenShift 5.0: commands, real install logs, CPU/RAM resize, troubleshooting, cluster snapshot script | codeready-containers, crc, devops, ex280, hyper-v, install-g | 1 | 2026-12-01 |
| [openshift-agent-runbooks](https://github.com/SarmadBytes/openshift-agent-runbooks) | Read-only-first OpenShift troubleshooting runbooks an AI agent (Claude Code, Codex, Gemini CLI) can follow on production clusters: cluster check, ask-first changes, full audit trail | ai-agents, claude-code, day2-operations, kubernetes, openshi | 0 | 2026-11-27 |
| [openshift-rbac-auditor](https://github.com/SarmadBytes/openshift-rbac-auditor) | Quarterly access review for OpenShift: who has Edit/View in every project, LDAP aliases resolved, groups expanded, raw JSON kept as evidence | access-review, compliance, ldap, openshift, python, rbac, se | 0 | 2026-11-04 |
| [ocp-capacity-reporter](https://github.com/SarmadBytes/ocp-capacity-reporter) | OpenShift capacity report from Prometheus + API data: CPU, memory, storage per node and namespace over months, one HTML report | capacity-planning, monitoring, openshift, prometheus, python | 0 | 2026-11-04 |
| [odf-storage-usage-report](https://github.com/SarmadBytes/odf-storage-usage-report) | Real PVC usage per project on OpenShift Data Foundation: read-only, kubelet stats + CephCluster status, near-full and resize lists | ceph, day2-operations, kubernetes, odf, openshift, python, s | 0 | 2026-11-04 |
| [ocp-node-image-prune](https://github.com/SarmadBytes/ocp-node-image-prune) | Free disk on OpenShift nodes: prune unused CRI-O images across one or many clusters, dry run first, HTML before/after report | cri-o, day2-operations, disk-pressure, kubernetes, openshift | 0 | 2026-11-04 |
| [ocp-node-connectivity-checker](https://github.com/SarmadBytes/ocp-node-connectivity-checker) | Check network reachability from every OpenShift node to a destination in one run (oc debug + curl), with logs and a summary table | bash, day2-operations, kubernetes, networking, openshift | 0 | 2026-10-05 |
| [openshift-field-notes](https://github.com/SarmadBytes/openshift-field-notes) | Real OpenShift production problems and how they were fixed: SCC, certificates, upgrades, nodes, storage | kubernetes, openshift, red-hat, runbooks, troubleshooting | 1 | 2026-10-05 |
<!-- PROJECTS:END -->

**Making open-source tools run on OpenShift.** Many popular projects break under OpenShift's `restricted-v2` SCC (random UIDs, no root). I fix that upstream where I can, and publish "for OpenShift" versions with full credit where I can't.

### Latest field notes
Real production problems and exactly how they were fixed → [openshift-field-notes](https://github.com/SarmadBytes/openshift-field-notes)
<!-- NOTES:START -->
- #007 · [Graceful node reboot](https://github.com/SarmadBytes/openshift-field-notes/tree/main/issues/007-graceful-node-reboot)
- #006 · [Extend node root disk](https://github.com/SarmadBytes/openshift-field-notes/tree/main/issues/006-extend-node-root-disk)
- #005 · [Ingress ssl certificate](https://github.com/SarmadBytes/openshift-field-notes/tree/main/issues/005-ingress-ssl-certificate)
- #004 · [Nodejs permission denied](https://github.com/SarmadBytes/openshift-field-notes/tree/main/issues/004-nodejs-permission-denied)
- #003 · [Vsphere permissions](https://github.com/SarmadBytes/openshift-field-notes/tree/main/issues/003-vsphere-permissions)
- #002 · [Service account token 4.17](https://github.com/SarmadBytes/openshift-field-notes/tree/main/issues/002-service-account-token-4.17)
- #001 · [Pod crashloop](https://github.com/SarmadBytes/openshift-field-notes/tree/main/issues/001-pod-crashloop)
<!-- NOTES:END -->

## My OpenShift AI lab
Everything I publish is tested here first.

```mermaid
flowchart LR
  subgraph WS["ThinkStation P920 · Proxmox VE 9"]
    direction TB
    GPU["NVIDIA RTX 3060<br/>PCIe passthrough"]
    subgraph SNO["Single-Node OpenShift 4.x"]
      direction TB
      ODF["ODF LVM storage"]
      NFD["Node Feature Discovery"] --> GPUOP["NVIDIA GPU Operator"]
      GPUOP --> RHOAI["OpenShift AI"]
      RHOAI --> SERVE["Model serving · vLLM"]
      CNV["OpenShift Virtualization"]
      GITOPS["OpenShift GitOps"]
    end
    GPU --> SNO
  end
  subgraph LAP["Workstation · Windows 11 + Hyper-V"]
    direction TB
    DEV["oc · Ansible · Python"]
    CRC["OpenShift Local 5.0 (CRC)<br/>daily learning cluster · 24 vCPU / 32 GiB"]
  end
  DEV -->|GitOps| GITOPS
  SANDBOX["Red Hat Developer Sandbox<br/>restricted-v2 tests"] -.-> DEV
```

## Toolbox
- **Platform:** OpenShift 4.x and 5 · OpenShift Local (CRC) · Kubernetes · ACM · ACS · ODF/Ceph · Quay · OpenShift Virtualization · RHV
- **Delivery:** Argo CD · Tekton · Helm · Kustomize · Ansible/AAP · Terraform · GitHub Actions
- **Observe & secure:** Prometheus/PromQL · Grafana · Dynatrace · ELK · SCC · NetworkPolicy · Keycloak
- **Code:** Python · Bash · YAML
- **AI infra:** OpenShift AI · NVIDIA GPU Operator · vLLM

## Now
<!-- NOW:START -->
- 🔧 Building: OpenShift AI + NVIDIA GPU Operator on Single-Node OpenShift
- 📦 Shipped: 7 public OpenShift repos — 5 day-2 tools, AI-agent runbooks and an OpenShift Local 5.0 install guide (Nov–Dec 2026) · next: OpenShift security baseline (PCI-DSS control map) and a GitOps + ACM starter
- 🎓 Studying: RHCA in OpenShift track (EX280 → EX380), NVIDIA NCA-AIIO
<!-- NOW:END -->

---
<sub>OpenShift is a trademark of Red Hat, LLC. Kubernetes is a registered trademark of The Linux Foundation. Personal profile — not affiliated with either. · Last updated: <!-- DATE:START -->2026-12-04<!-- DATE:END --></sub>
