# 04 — Users, Assets, Managed SSH Credentials and Permissions

[← Private DNS and TLS](03-private-dns-and-tls.md) | [Next: session controls →](05-session-controls-and-auditing.md)

## Identity is not the target account

The distinction that helped me understand the PAM model was that the engineer signs into JumpServer as their personal identity, but the target Linux machine sees a login to a managed local account.

```mermaid
sequenceDiagram
    participant E as engineer01
    participant J as JumpServer
    participant L as Linux target
    E->>J: Authenticate as engineer01
    J->>J: Check asset and account permission
    J->>L: SSH as pam-admin using stored private key
    L-->>J: Shell for pam-admin
    J-->>E: Brokered terminal
    J->>J: Attribute session and commands to engineer01
```

This was a credential-brokering exercise, not an Active Directory integration or dynamic just-in-time account creation. An enterprise PAM may also provision temporary accounts, request approval or elevate an existing account, but the presence of PAM alone does not establish which mechanism it uses.

## Step 1 — Create an operator identity

In JumpServer's user management I created the lab user `engineer01` (display name Infrastructure Engineer) with the System Operator role, then grouped the identity under `Infrastructure-Team`. I used a separate administrator identity to configure policies and inspect audits. Administrator MFA and password change were completed; operator MFA for every native-SSH method was not independently proven.

## Step 2 — Prepare the target asset

The reused EC2 target was `Security-Lab-Linux-Target`, private IP `10.10.2.20`. Its SSH endpoint was TCP 22. I restricted its SSH inbound access to the PAM security group instead of opening TCP 22 to the internet or all VPN clients. The separate scanner source was added later in Project 03.

SG references allow access from interfaces associated with the explicitly referenced SG. A source IP/CIDR is an alternative when the original source is routed or when a group cannot be selected. Use the same VPC's appropriate SG reference for direct PAM-to-target traffic.

From the target's SSM administrative session, create a local account without granting sudo. Representative setup:

```bash
sudo adduser --disabled-password --gecos "" pam-admin
sudo install -d -m 700 -o pam-admin -g pam-admin /home/pam-admin/.ssh
sudo passwd -S pam-admin
sudo -l -U pam-admin
```

Observed later:
```text
pam-admin L 2026-11-29 0 99999 7 -1
User pam-admin is not allowed to run sudo on ip-10-10-2-20.
```

The locked password status did not prevent public-key SSH on this lab's OpenSSH configuration. A locked password is not a general statement that all account authentication methods are disabled.

## Step 3 — Create and install a managed SSH key

I generated an encrypted Ed25519 key on the PAM server in a protected directory, placed its public key into the target account's `authorized_keys`, and kept the private key with PAM. A reproducible equivalent:

```bash
# On the PAM EC2 as root
umask 077
mkdir -p /root/pam-credentials
ssh-keygen -t ed25519 -f /root/pam-credentials/pam-admin -C pam-admin
```

On the target, append only the corresponding public key (replace the placeholder with the generated public key):

```bash
sudo tee -a /home/pam-admin/.ssh/authorized_keys >/dev/null <<'KEY'
<GENERATED_PUBLIC_KEY>
KEY
sudo chown pam-admin:pam-admin /home/pam-admin/.ssh/authorized_keys
sudo chmod 600 /home/pam-admin/.ssh/authorized_keys
```

Test in the correct direction, from PAM to target:

```bash
ssh -i /root/pam-credentials/pam-admin pam-admin@10.10.2.20
```

The initial test failed because I attempted the SSH test from the wrong machine. Another error was an incorrect key passphrase. Once entered correctly, JumpServer accepted the key. The engineer never needed the target private key or the target account's password.

## Step 4 — Register Linux asset and account in JumpServer

In the JumpServer console:
1. Create/register a Linux host asset with name `Security-Lab-Linux-Target`, address `10.10.2.20`, platform Linux, protocol SSH on 22.
2. Note that SFTP appears by default: it is a file-transfer subsystem carried over SSH, not a separate public service. This registration did not prove every SFTP action was authorized or tested.
3. Add the asset account `pam-admin`, using its SSH private key and the correct key passphrase. No password was required on the target.
4. Validate the account connection.

## Step 5 — Grant the minimum intended application access

I created an asset authorization policy associating the engineer/user group, the Linux target, and the selected `pam-admin` account, permitting intended SSH access. I tested as the engineer rather than using an administrator session to validate the policy.

A JumpServer system role controls what the identity may do in the platform; an asset permission controls which asset/account/protocol it can connect to. The Linux account's own permissions still determine which OS commands succeed. Naming the account `pam-admin` does not give it Linux administrator privileges.

## Step 6 — Connect and verify

After resolving a web-terminal responsiveness issue (see diary), I connected as the engineer. The shell prompt was `pam-admin@ip-10-10-2-20`.

```bash
hostname
whoami
id
date
```

The target saw `pam-admin` and later SSH login evidence from `10.10.2.10`, the JumpServer private address, not the Windows tunnel address. JumpServer attributed the session to `engineer01`.

**Result:** a real identity-to-managed-account session was brokered successfully without giving the engineer a reusable target credential.
