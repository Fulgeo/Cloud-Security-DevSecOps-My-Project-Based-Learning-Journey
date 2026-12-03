# Cloud Security & DevSecOps — My Project-Based Learning Journey

**From SOC L1 investigations to building, securing, and observing cloud infrastructure.**

I work as an L1 cybersecurity/SOC analyst. In my day-to-day work I investigate alerts and review evidence. I started this repository because I wanted to understand the systems behind those alerts: how cloud networks are built, how access is controlled, how services communicate, and what operational evidence is available when something fails.

This is **a learning journal, not a claim of production expertise**. I document the sequence of work, my mistakes, troubleshooting hypotheses, what actually fixed an issue, and what remains unverified. My method is **build → break or observe → investigate → fix → validate → document**.

## Learning direction

My longer-term goal is to develop **AWS Cloud Security and DevSecOps** skills through practical projects. The roadmap below is a working learning plan, not a verbatim copy of an earlier course syllabus.

| Stage | Focus | Status |
|---|---|---|
| 01 | AWS fundamentals, networking, IAM and Linux | Practiced in Project 01 |
| 02 | Secure connectivity, private DNS and monitoring | Project 01 validated |
| 03 | AWS logging: CloudTrail, CloudWatch, VPC Flow Logs | Planned |
| 04 | Threat detection and incident investigation: GuardDuty | Planned |
| 05 | DevSecOps foundations: Git, CI/CD, secrets and scanning | Planned |
| 06 | Infrastructure as Code and security automation | Planned |

The sequence may change as I learn. Each project will have its own folder and evidence-based write-up.

I also added two security engineering projects before moving to AWS-native monitoring: private privileged access management (Project 02) and vulnerability assessment/remediation (Project 03). Both reuse the Project 01 network rather than rebuilding the foundation.

## Project index

### [Project 01 — AWS WireGuard VPN + Private DNS](projects/01-aws-vpn-private-dns/README.md)

I built an AWS VPC from scratch, deployed a Linux EC2 instance, managed it through Session Manager, installed WireGuard, connected Windows and Android clients, added an Unbound DNS resolver, implemented DNS query logging, and tested recovery after reboot.

**Read in order:**

1. [Project overview and architecture](projects/01-aws-vpn-private-dns/README.md)
2. [01 — AWS foundations: VPC, subnets, routes, Internet Gateway](projects/01-aws-vpn-private-dns/01-aws-network-foundations.md)
3. [02 — EC2, IAM, Session Manager and Linux](projects/01-aws-vpn-private-dns/02-ec2-iam-linux.md)
4. [03 — WireGuard server and client setup](projects/01-aws-vpn-private-dns/03-wireguard-setup.md)
5. [04 — Private DNS with Unbound](projects/01-aws-vpn-private-dns/04-unbound-private-dns.md)
6. [05 — Troubleshooting diary: mistakes, evidence and fixes](projects/01-aws-vpn-private-dns/05-troubleshooting-diary.md)
7. [06 — DNS logging, retention and security controls](projects/01-aws-vpn-private-dns/06-logging-and-hardening.md)
8. [07 — Validation, reboot recovery and limitations](projects/01-aws-vpn-private-dns/07-validation-and-lessons.md)

### [Project 02 — AWS Private PAM with JumpServer](projects/02-aws-jumpserver-pam/README.md)

I extended the existing VPN into the private subnet, configured the VPN EC2 as a restricted NAT instance, deployed JumpServer CE, configured private HTTPS with a lab CA, and brokered SSH access to a Linux target. I explored asset permissions, managed credentials, command recording, live session controls, revocation and native SSH access.

**Read in order:**

1. [Project overview and architecture](projects/02-aws-jumpserver-pam/README.md)
2. [01 — Private subnet connectivity, NAT and VPN routes](projects/02-aws-jumpserver-pam/01-private-networking-and-nat.md)
3. [02 — EC2 preparation, Docker and JumpServer deployment](projects/02-aws-jumpserver-pam/02-jumpserver-deployment.md)
4. [03 — Private DNS, PKI, HTTPS and VPN access](projects/02-aws-jumpserver-pam/03-private-dns-and-tls.md)
5. [04 — Users, assets, managed SSH credentials and permissions](projects/02-aws-jumpserver-pam/04-identities-assets-and-access.md)
6. [05 — Sessions, audits, command controls and access revocation](projects/02-aws-jumpserver-pam/05-session-controls-and-auditing.md)
7. [06 — Native SSH gateway and credential lifecycle](projects/02-aws-jumpserver-pam/06-native-ssh-and-credential-lifecycle.md)
8. [07 — Troubleshooting diary](projects/02-aws-jumpserver-pam/07-troubleshooting-diary.md)
9. [08 — Validation, security limitations and lessons](projects/02-aws-jumpserver-pam/08-validation-and-lessons.md)

### [Project 03 — AWS Vulnerability Assessment and Remediation with Nessus](projects/03-aws-nessus-vulnerability-management/README.md)

I deployed Nessus on a dedicated private EC2 instance and completed seven successive scans of the Linux target: host discovery, port discovery, unauthenticated assessment, standard and elevated SSH assessments, controlled Apache vulnerability detection, and remediation validation. I verified package evidence against a vendor advisory and confirmed the patch with a fresh authenticated scan.

**Read in order:**

1. [Project overview and architecture](projects/03-aws-nessus-vulnerability-management/README.md)
2. [01 — Dedicated Nessus deployment and private access](projects/03-aws-nessus-vulnerability-management/01-nessus-deployment.md)
3. [02 — Host and port discovery, non-credentialed scanning](projects/03-aws-nessus-vulnerability-management/02-discovery-and-non-credentialed.md)
4. [03 — Credentialed scans and privilege comparison](projects/03-aws-nessus-vulnerability-management/03-credentialed-and-elevated-scans.md)
5. [04 — Controlled vulnerability detection and finding analysis](projects/03-aws-nessus-vulnerability-management/04-vulnerability-detection.md)
6. [05 — Patch remediation and validation](projects/03-aws-nessus-vulnerability-management/05-remediation-and-validation.md)
7. [06 — Troubleshooting diary](projects/03-aws-nessus-vulnerability-management/06-troubleshooting-diary.md)
8. [07 — Final assessment report and lessons](projects/03-aws-nessus-vulnerability-management/07-assessment-report-and-lessons.md)

## What I want readers to take away

I don't want to present a polished configuration as if everything worked on the first try. For me, cloud security learning is also about **understanding failure modes**, testing assumptions with logs and packet captures, and knowing what a test does *not* prove.

## Repository safety

All configurations are **sanitized examples**. Never upload WireGuard or SSH private keys, CA private keys, real client configurations, AWS credentials, account identifiers, public endpoints, connection tokens, Nessus activation codes, packet captures, or sensitive DNS and session logs. Lab private CIDRs are shown to explain architecture. Costs and AWS availability vary by account and region.

## Sharing

A draft LinkedIn announcement is in [LINKEDIN_POST.md](LINKEDIN_POST.md). Feedback and constructive technical corrections are welcome.
