# Tsouata Tchoupou Leslie Cheela — Network & Cybersecurity Engineering Portfolio

**Network & Security Engineer at NEXT'IN Solution** | BTech in Computer Network and System Maintenance, IUGET Bonamoussadi | Douala, Cameroon.  
📧 lesliecheela@gmail.com · 🔗 [LinkedIn](https://www.linkedin.com/in/tsouata-cheela-ba982a288) · 💻 [GitHub](https://github.com/TsouataCheela)

This portfolio documents enterprise security deployments and research architectures I have engineered across banking, corporate, and simulated environments. Each project outlines the operational gap, the technical architecture implemented, and the resulting security posture.

---

## 1. Layer 2 Zero Trust Network Access (ZTNA) & Endpoint Compliance
**January 2026**

**Context:** Client Production Deployment (Team Implementation)  
**Stack:** FortiNAC, Active Directory (Group Policy Objects), Windows Domain Endpoints (50+ workstations)

### The Problem
The client needed to enforce Zero Trust Network Access at Layer 2 of the OSI model so that unmanaged or non-compliant devices could not access sensitive internal resources simply by plugging into the corporate LAN. Manually deploying visibility agents across dozens of employee workstations was slow and prone to configuration drift.

### Architecture & Implementation
Working within the deployment team, I led the automated endpoint onboarding and compliance-tracking pipeline connecting corporate workstations to the FortiNAC server:
* **Automated Agent Rollout:** Packaged and deployed the FortiNAC Persistent Agent across **50+ domain-joined Windows endpoints** using Active Directory Group Policy Objects (GPO), ensuring silent, uniform installation without disrupting daily operations.
* **Continuous Posture Telemetry:** Configured the persistent agents to collect hardware, OS, and security posture telemetry from each workstation and report it directly to the FortiNAC appliance.
* **Identity-to-Network Enforcement:** Mapped the end-to-end authentication flow—tracking a user from initial Active Directory workstation sign-in through FortiNAC compliance verification before dynamically assigning network access privileges to reach sensitive corporate targets.

### The Outcome
* **Automated 100% agent coverage** across 50+ corporate endpoints via GPO, eliminating manual installation overhead.
* **Enforced pre-admission compliance checks** at Layer 2, ensuring endpoints are verified and authenticated before accessing sensitive corporate segments.

---

## 2. Enterprise Privileged Access Management (PAM) & Session Auditing
**March 2026 - July 2026**

**Context:** Production Deployment — GIE-GCB (GCB Banking Group)  
**Stack:** WALLIX Bastion (v12.0.9), WALLIX Access Manager (v5.1.2), Active Directory (LDAP), Windows Server (RDP), Linux (SSH), CIFS Storage

### The Problem
The organization managed roughly 50 Windows and Linux production servers without centralized privileged access controls. Administrators relied on shared local credentials, lacked granular authorization rules, and left no auditable trail of actions taken during remote maintenance sessions. Thus, creating significant compliance and insider-threat risks.

### Architecture & Implementation
I deployed an on-premises Privileged Access Management infrastructure using WALLIX Bastion and WALLIX Access Manager as the single entry point for all administrative traffic:
* **Centralized Authentication:** Integrated WALLIX with Active Directory via LDAP to enforce identity-based access tied directly to existing corporate user accounts.
* **Protocol Proxying:** Configured WALLIX Access Manager to broker all administrative connections like routing Windows administration over RDP and Linux/network administration over SSH, by eliminating direct network exposure of target servers.
* **Credential Vaulting & Workflows:** Replaced static, shared admin passwords with automated password vaulting and approval workflows, ensuring credentials are injected rather than revealed to end users.
* **Remote Session Recording:** Configured real-time capture of all RDP and SSH sessions, exporting video and metadata logs to an isolated CIFS storage share to prevent tampering on the Bastion host.

### The Outcome
* **100% session accountability** across ~50 critical production servers, eliminating anonymous shared-account usage.
* **Complete audit readiness** through tamper-evident session recordings linked to individual Active Directory identities.

---

## 3. Centralized Authentication & Multi-Factor Enforcement (MFA)
**August 2026 - November 2026**

**Context:** Proof of Concept & Production Customer Deployment  
**Stack:** FortiAuthenticator, FortiGate Firewalls, Active Directory (LDAP), WALLIX Bastion, Windows Server (FortiAuthenticator Agents), Cisco & Huawei Switches (RADIUS/AAA), MikroTik Routers, FortiToken Mobile, Email OTP

### The Problem
Infrastructure devices across the environment relied on fragmented authentication like mixing local device accounts, shared enable passwords, and single-factor Active Directory logins. A single compromised credential on a switch, firewall, or server could grant unrestricted administrative access without a secondary verification barrier.

### Architecture & Implementation
After validating the full authentication chain in a controlled Proof of Concept (POC), I rolled out FortiAuthenticator at the customer site as a unified identity and MFA hub without altering the existing AD schema:
* **Directory Integration:** Linked FortiAuthenticator to Active Directory via a read-only LDAP service account to synchronize user identities while centralizing token and policy management.
* **Network Infrastructure Hardening:** Configured FortiGate firewalls, Cisco and Huawei switches (RADIUS/AAA), and MikroTik routers to authenticate all CLI and web management logins against FortiAuthenticator.
* **Server & PAM MFA Enforcement:** Installed FortiAuthenticator Windows Agents directly on Windows servers to enforce MFA at the OS logon screen, and integrated WALLIX Bastion via RADIUS so privileged sessions require two-factor verification.
* **Token Provisioning:** Deployed FortiToken Mobile (TOTP) alongside Email OTP fallback across administrative staff.

### The Outcome
* **Eliminated single-factor administrative access** across firewalls, switches, routers, Windows servers, and PAM gateways.
* **Reduced local account exposure** by restricting local device credentials strictly to offline break-glass emergency accounts.

---

## 4. Analysis of Administrative Sessions using SSH & RDP in a Zero-Trust Environment (BTech Thesis)
**April 2026 - July 2026**

**Context:** Bachelor of Technology Research Project — IUGET  
**Stack:** JumpServer (PAM), OpenZiti - ZTNA (Controller & Edge Router), Wazuh (SIEM), PNETLab

### The Problem
Traditional perimeter defenses and VPNs grant overly broad network access once an administrator authenticates, leaving critical servers exposed to lateral movement if a jump host or credential is compromised. My research focused on combining network-layer micro-segmentation with application-layer session auditing to secure SSH and RDP administration.

### Architecture & Implementation
I built and evaluated a multi-layered Zero Trust simulation environment inside PNETLab integrating three core open-source technologies:
* **Layer 3 Zero-Trust Overlay (OpenZiti):** Deployed an OpenZiti Controller and Edge Router to establish an identity-based overlay network operating at Layer 3. All target infrastructure remained dark on the underlying network, packets could only route after cryptographic identity verification and explicit policy authorization.
* **Privileged Access Gateway (JumpServer):** Positioned JumpServer behind the Ziti overlay to act as the unified bastion for SSH and RDP sessions, isolating target credentials in a vault and enforcing role-based access rules.
* **Real-Time Threat & Session Analysis (Wazuh):** Integrated Wazuh agents and log collectors across the environment to ingest authentication events, command histories, and session telemetry for centralized anomaly detection and forensic auditing.

### The Outcome
* **Validated defense-in-depth administration:** Demonstrated that compromising network connectivity alone cannot expose target hosts without passing both OpenZiti cryptographic identity policies and JumpServer PAM controls.
* **Centralized forensic visibility:** Correlated network overlay logs with PAM session events in Wazuh to detect unauthorized command execution and anomalous login behavior.

---

## 5. Automated Network Service Reliability & Watchdog Utility
**April 2026 - June 2026**

**Context:** Systems & Linux Programming Project — IUGET  
**Stack:** C, Bash Scripting, Linux System Services (systemd/daemons), Socket Programming

### The Problem
In multi-service Linux network environments, silent daemon crashes or hung network services can degrade connectivity and delay incident response when administrators rely solely on manual checks or slow polling intervals.

### Architecture & Implementation
I developed a lightweight, low-overhead monitoring and recovery utility combining C and Bash to automate service health verification across Linux hosts:
* **Core Health Engine (C):** Built a compiled C monitoring module to inspect process states, verify active network sockets, and minimize CPU/memory footprint compared to heavy interpreted agents.
* **Automated Recovery & Logging (Bash):** Wrote modular Bash orchestration scripts triggered upon fault detection to cleanly restart failed network services, verify post-recovery responsiveness, and log structured incident timestamps for operational review.

### The Outcome
* **Reduced mean time to recovery (MTTR)** for critical Linux network services through automated fault detection and self-healing restarts.
* **Minimal resource overhead**, making the tool suitable for resource-constrained network appliances and edge servers.
