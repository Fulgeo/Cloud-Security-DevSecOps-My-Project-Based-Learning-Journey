# Project 02 — Building a Private Privileged Access Management Lab on AWS

**Status:** Functional lab validated 28–30 November 2026, with final PAM exploration completed on 1 December. **Scope:** learning environment, not production deployment.

[← Learning journey](../../README.md) | [Previous project: WireGuard and private DNS](../01-aws-vpn-private-dns/README.md) | [Next: private networking →](01-private-networking-and-nat.md)

## The problem I wanted to solve

As a SOC L1 analyst, I had encountered privileged SSH activity and needed to understand how a PAM solution can associate a human identity with access to a shared or managed operating-system account. Instead of only learning terminology, I wanted to deploy a real PAM platform, restrict the network path, authenticate an engineer, broker SSH sessions without disclosing the target key, and observe and revoke access.

I reused the VPC, WireGuard and Unbound infrastructure from Project 01. The new requirement was to reach private workloads securely and give them limited outbound internet access for updates. I built a low-cost NAT instance using the existing VPN EC2 rather than a managed NAT Gateway, then deployed JumpServer Community Edition in the private subnet.

## Architecture

```mermaid
flowchart LR
    PC["Windows / Android<br/>10.20.0.2–.4"]
    NET["Internet"]
    SSM["AWS Systems Manager<br/>Session Manager"]
    subgraph VPC["AWS VPC 10.10.0.0/16 • ap-southeast-2"]
      IGW["Internet Gateway"]
      subgraph PUB["Public subnet 10.10.1.0/24"]
        VPN["EC2 10.10.1.159<br/>WireGuard wg0: 10.20.0.1<br/>Unbound DNS + NAT instance"]
      end
      subgraph PRIV["Private subnet 10.10.2.0/24"]
        PAM["JumpServer CE<br/>10.10.2.10<br/>pam.lab.test"]
        TARGET["Linux SSH target<br/>10.10.2.20<br/>pam-admin"]
      end
    end
    PC -->|"UDP 51820 encrypted tunnel"| NET
    NET --> IGW --> VPN
    VPN -->|"VPN-only HTTPS 443 / SSH gateway 2222"| PAM
    PAM -->|"SSH 22 • managed key"| TARGET
    PAM -.->|"HTTP/HTTPS updates"| VPN
    TARGET -.->|"HTTP/HTTPS updates"| VPN
    SSM -.->|"agent-initiated management"| VPN
    SSM -.-> PAM
    SSM -.-> TARGET
```

The private EC2 instances do not need public IPv4 addresses or public inbound SSH. The VPN handles the user-facing access path; the NAT rules handle private-subnet outbound web traffic. They are different functions on the same host.

## Environment at a glance

| Item | Lab configuration |
|---|---|
| AWS Region / VPC | Sydney, `ap-southeast-2`; `10.10.0.0/16` |
| Public / private subnets | `10.10.1.0/24` / `10.10.2.0/24` |
| VPN and NAT instance | Existing `t3.micro`, `10.10.1.159`, WireGuard `10.20.0.1` |
| PAM | EC2 `m7i-flex.large`, 2 vCPU, 8 GiB RAM, 60 GiB root volume, 4 GiB swap, Ubuntu 24.04 LTS |
| PAM software | JumpServer `v4.10.22-ce`, Docker, PostgreSQL, Redis; Lion/Chen disabled |
| PAM address | `10.10.2.10`, `https://pam.lab.test`, native SSH gateway TCP 2222 |
| Managed asset | `Security-Lab-Linux-Target`, Ubuntu 24.04 LTS, `10.10.2.20`, TCP 22 |
| Identities | JumpServer `admin`, `engineer01`; target local Linux account `pam-admin` |
| TLS trust | Lab private root CA and server certificate for `pam.lab.test`; trusted on participating clients |
| System administration | AWS Systems Manager Session Manager |

## Important design decisions

- Use AWS because the attempted Azure free trial was unavailable to me. Reuse the existing AWS foundation rather than rebuilding it.
- Keep PAM and the target in the private subnet. Grant narrow VPN and SSH access, use a separate target key, and retain SSM for administrative recovery.
- Use a native HTTPS endpoint backed by my own lab CA; do not expose the PAM website or SSH gateway to the public internet.
- Use a minimal JumpServer deployment focused on Linux SSH, avoiding optional Windows/database components and Portainer.
- Keep application authorization separate from Linux authorization. A PAM account named `pam-admin` does not automatically have sudo.
- Keep costs manageable: the PAM VM was stopped when I moved on to the dedicated Nessus instance.

## Reading order

1. [01 — Private subnet connectivity, NAT and VPN routes](01-private-networking-and-nat.md)
2. [02 — EC2 preparation, Docker and JumpServer deployment](02-jumpserver-deployment.md)
3. [03 — Private DNS, PKI, HTTPS and VPN access](03-private-dns-and-tls.md)
4. [04 — Users, assets, managed SSH credentials and permissions](04-identities-assets-and-access.md)
5. [05 — Sessions, audits, command controls and access revocation](05-session-controls-and-auditing.md)
6. [06 — Native SSH gateway and credential lifecycle](06-native-ssh-and-credential-lifecycle.md)
7. [07 — Troubleshooting diary](07-troubleshooting-diary.md)
8. [08 — Validation, security limitations and lessons](08-validation-and-lessons.md)

**Safety:** The lab IPs are private and the usernames are synthetic lab identities. Keys, passwords, tokens, AWS resource IDs, public IPs and raw sensitive logs are omitted. Commands that reconstruct a setup are labeled as examples where the original command was not retained.
