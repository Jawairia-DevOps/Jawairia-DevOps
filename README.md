
<p align="center">
  <img src="banner.svg" alt="Blueprint banner: Jawairia, Cloud and DevOps Engineer" width="100%">
</p>

## SHEET 01 &nbsp;|&nbsp; PROFILE

| | |
|---|---|
| **Name** | Jawairia |
| **Role** | Cloud & DevOps Engineer (early career) |
| **Location** | Islamabad, Pakistan |
| **Education** | BS Information Technology, University of Agriculture Peshawar (CGPA 3.58 / 4.00) |
| **Certified** | AWS Certified Solutions Architect - Associate (SAA-C03), Aug 2026 |
| **Started** | DevOps journey, mid-2025 |
| **Approach** | Build it on Linux and AWS, secure it, document every step |

---

## SHEET 02 &nbsp;|&nbsp; PROJECT: LINUX SERVER ON AWS EC2

A Linux server on AWS EC2, built and secured in 9 phases, with 25 screenshots as proof.

```mermaid
flowchart LR
    U([Internet]) --> FW[Firewall<br/>iptables]
    FW --> EC2[EC2 Linux server<br/>SSH hardened]
    EC2 --> NG[Nginx<br/>web server]
    EC2 --> LV[(LVM<br/>storage)]
    LV --> BK[Backups<br/>cron + Bash]

    classDef part fill:#0a4585,stroke:#7dd3fc,color:#ffffff
    class FW,EC2,NG,LV,BK part
```

**Tools:** AWS EC2, Linux, LVM, Nginx, iptables, SSH hardening, cron, Bash

[View repository](https://github.com/Jawairia-DevOps/linux-server-provisioning-hardening)

---

## SHEET 03 &nbsp;|&nbsp; PROJECT: DISASTER RECOVERY AND BUSINESS CONTINUITY

Final year project. I tested how virtual machines stay online when a host fails or gets overloaded, using VMware Hands-on Labs.

```mermaid
flowchart TB
    VC[vCenter<br/>manages the cluster]
    subgraph Cluster[Cluster]
        H1[Host 1<br/>virtual machines]
        H2[Host 2<br/>virtual machines]
    end
    VC --- H1
    VC --- H2
    H1 -- "HA: VMs restart if a host fails" --> H2
    H1 -. "vMotion: live migration" .-> H2
    DRS[DRS<br/>balances the load] --> Cluster

    classDef part fill:#0a4585,stroke:#7dd3fc,color:#ffffff
    class VC,H1,H2,DRS part
```

**Tools:** VMware, High Availability (HA), DRS, vMotion

[View repository](https://github.com/Jawairia-DevOps/vmware-disaster-recovery-continuity-plan)

---

## SHEET 04 &nbsp;|&nbsp; TOOLBOX

| Area | Tools |
|---|---|
| Operating system | Linux |
| Scripting | Bash |
| Cloud | AWS (EC2, IAM, Budgets) |
| Web and network | Nginx, iptables, SSH |
| Storage and backup | LVM, cron |
| Virtualization | VMware (HA, DRS, vMotion) |
| Version control | Git, GitHub |
| Containers and CI/CD | Docker, CI/CD (hands-on) |

---

## SHEET 05 &nbsp;|&nbsp; EXPERIENCE AND CERTIFICATES

| When | What | Where |
|---|---|---|
| Sep 2026 | DevOps Intern (remote, one month) | Progree |
| May 2026 - now | Cloud & DevOps Trainee (online) | MISE Academy |

| When | Certificate | Issuer |
|---|---|---|
| Aug 2026 | AWS Certified Solutions Architect - Associate (SAA-C03) | AWS |
| Feb 2026 | Cloud and DevOps with AI Bootcamp | Exlearn Technologies |
| Dec 2025 | Essentials of Cloud Certificate | ISC2 (Coursera) |
| Nov 2025 | Linux Fundamentals | LearnQuest (Coursera) |
| Oct 2025 | Git Basics for DevOps | KodeKloud (Coursera) |

---

## SHEET 06 &nbsp;|&nbsp; ROADMAP

```mermaid
flowchart LR
    A[Done<br/>Linux hardening on EC2] --> B[Done<br/>VMware DR project]
    B --> C[Done<br/>AWS SAA-C03]
    C --> D[Now<br/>Docker, CI/CD,<br/>cybersecurity]
    D --> E[Next<br/>AWS disaster<br/>recovery project]
    E --> F[Next<br/>Security-focused<br/>AWS project]

    classDef done fill:#0a4585,stroke:#7dd3fc,color:#ffffff
    classDef now fill:#b45309,stroke:#fbbf24,color:#ffffff
    classDef next fill:#ffffff,stroke:#0a4585,color:#0a4585,stroke-dasharray:4 3
    class A,B,C done
    class D now
    class E,F next
```

---

## CONTACT

GitHub: [Jawairia-DevOps](https://github.com/Jawairia-DevOps)

<!-- Add your LinkedIn link here when you are ready:
LinkedIn: [Your Name](https://www.linkedin.com/in/YOUR-NAME) -->
