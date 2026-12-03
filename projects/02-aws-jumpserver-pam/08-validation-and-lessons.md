# 08 — Final Validation, Security Limitations and Lessons

[← Troubleshooting](07-troubleshooting-diary.md) | [Back to project overview](README.md) | [Next project: Nessus →](../03-aws-nessus-vulnerability-management/README.md)

## Test matrix (27 November–1 December 2026)

| Test | Evidence / observation | Outcome |
|---|---|---|
| Private internet access | Target HTTPS 200, matching egress IP, NAT counters | Pass |
| VPN to private subnet | Windows and Android ICMP after scoped routing | Pass |
| JumpServer deployment | nginx replied 200 locally; containers running | Pass |
| Private DNS and HTTPS | `pam.lab.test` browser login, private CA setup | Pass |
| Administrator authentication | Password changed, MFA enabled | Pass |
| Managed SSH credential | Encrypted key accepted; PAM-to-target connection | Pass |
| Engineer authorization | Engineer could select assigned Linux asset | Pass |
| Target identity | Shell as `pam-admin`, SSH from PAM private IP | Pass |
| Session auditing | User, asset, account, command and output logged | Pass |
| Live actions | Monitor, pause and terminate explored/tested | Pass |
| Command reject | Single `whoami` denied; multi-line test discrepancy | Partial |
| Asset permission revocation | Engineer asset list empty | Pass for new access |
| Linux privilege | `pam-admin` not allowed sudo | Pass |
| Native SSH | TCP 2222, menu, selected target, shell | Pass |
| Token SSH | Worked after credential paste method changed | Pass |
| Second Windows client | Separate /32 peer configured and later used | Pass |
| Replay file | KoKo creation/upload logs; playback not tested | Partial |
| Account push / automated rotation / AD or JIT integration | Discussed, deliberately skipped | Not implemented |

## What I learned

1. **A cloud route, an SG and a host firewall have different functions.** The route selects a next hop, AWS filters network access, and Linux determines what packets are forwarded.
2. **PAM is an access and accountability layer.** It can broker a shared OS account without distributing its reusable secret to every user.
3. **Authentication and authorization are different.** VPN membership, PAM authentication, asset permission and target OS privilege must each be considered.
4. **PKI trust is explicit.** The private CA signs the certificate; clients trust its public root, not its private key.
5. **Audit evidence provides human attribution.** PAM sessions and target logs can correlate shared-account SSH activity to a platform identity.
6. **Command filters are not enough.** My multi-line test showed why target-side privilege enforcement matters.
7. **Operational errors can look like security failures.** Incorrect routes, key passphrases and client browser behavior all affected this lab.

## Limitations and future work

- Single VPN/NAT, PAM and target hosts; no high availability, failover or capacity test.
- The NAT persistence configuration was saved, but the extended network's reboot recovery was not independently recorded.
- No AD, identity federation, approval/JIT workflow, automated account provisioning or credential rotation; role and license capabilities beyond the tested edition remain unverified.
- No proven enforcement against every shell command syntax or paste mode; complete OS-side least privilege remains separate.
- CA private key offline storage, certificate renewal, credential backup/recovery, removal of temporary secret copies, centralized logging, and formal production hardening remain future work.
- SSH gateway host-key pinning and MFA enforcement across every access method need further verification.
- The instance was stopped before deploying Nessus to reduce compute use. EBS and other resources can continue incurring charges even when an instance is stopped.

## What's next?

I moved from managing access to assessing vulnerabilities on the same private Linux target. [Project 03](../03-aws-nessus-vulnerability-management/README.md) documents the scanner deployment, credentialed assessment, package-based findings, remediation and rescanning.
