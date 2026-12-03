# 06 — Native SSH Gateway and Credential Lifecycle

[← Session controls](05-session-controls-and-auditing.md) | [Next: troubleshooting →](07-troubleshooting-diary.md)

## Step 1 — Expose the SSH gateway only through the VPN

The web terminal is not the only method to use PAM. JumpServer KoKo also accepts native SSH connections on TCP 2222. I allowed this destination from the authorized Windows VPN source in the PAM SG and VPN forwarding policy.

```bash
# VPN host: representative narrow forwarding rule
sudo iptables -A FORWARD -i wg0 -o ens5 -s 10.20.0.2/32 \
  -d 10.10.2.10/32 -p tcp --dport 2222 -m conntrack --ctstate NEW -j ACCEPT
sudo netfilter-persistent save
```

```powershell
Test-NetConnection pam.lab.test -Port 2222
```

Observed `TcpTestSucceeded : True`, source `10.20.0.2` via the WireGuard tunnel. This tests TCP reachability, not identity verification.

## Step 2 — Authenticate and select an authorized asset

```powershell
ssh -p 2222 engineer01@pam.lab.test
```

I reviewed the gateway's host-key fingerprint at first connection (independent out-of-band verification should be performed in a secure deployment), entered the engineer password, and obtained the JumpServer interactive menu. Entering `h` listed one authorized Linux target; selecting asset 1 connected to `pam-admin@10.10.2.20`.

```text
Connecting to pam-admin(pam-admin)@10.10.2.20
pam-admin@ip-10-10-2-20:~$ whoami
pam-admin
pam-admin@ip-10-10-2-20:~$ date
Sun Nov 29 16:59:05 UTC 2026
```

This was native SSH to the PAM gateway, not direct SSH from the Windows machine to the target. The target's last login source was `10.10.2.10`.

## Step 3 — Test the SSH wizard and connection token

JumpServer's SSH wizard generated a direct connection command with a temporary token-style username. I tested both the wizard method and the human-identity/account/asset selector format (IDs omitted):

```powershell
ssh -p 2222 'JMS-<TEMPORARY_CONNECTION_TOKEN_ID>@pam.lab.test'
ssh -p 2222 'engineer01#pam-admin#<ASSET_ID>@pam.lab.test'
```

The first method expects the corresponding generated connection credential, not necessarily the engineer's regular password. The second method worked with the engineer password. Token attempts initially failed; KoKo logs showed token authentication failures, whereas the human-identity method was accepted and created a recorded session. The observed fix was pasting the token credential with right-click instead of Ctrl+V in my terminal. The wizard connection then worked.

Never publish a connection token, token password, secret or actual asset UUID. The precise browser/terminal paste failure mechanism was not established.

## Step 4 — Add a second Windows VPN client

I generated a new client keypair, used a distinct tunnel address `10.20.0.4/32`, copied only the public key to a server peer entry, and imported/configured the Windows client profile. The client routes included the WireGuard and private lab subnets, DNS pointed to `10.20.0.1`, and the endpoint used the current public IP with UDP 51820. I kept the existing peers instead of duplicating a private key.

Example sanitized client configuration:

```ini
[Interface]
PrivateKey = <NEW_CLIENT_PRIVATE_KEY>
Address = 10.20.0.4/32
DNS = 10.20.0.1

[Peer]
PublicKey = <SERVER_PUBLIC_KEY>
Endpoint = <CURRENT_VPN_PUBLIC_IP>:51820
AllowedIPs = 10.20.0.0/24, 10.10.2.0/24
PersistentKeepalive = 25
```

Server peer:
```ini
[Peer]
PublicKey = <NEW_CLIENT_PUBLIC_KEY>
AllowedIPs = 10.20.0.4/32
```

Use the server's persisted WireGuard config and apply the peer using the working interface-specific tooling. Authorize individual destination/port combinations for the new peer, rather than automatically granting all traffic. Project 03 later confirmed access from this peer to Nessus.

## Step 5 — Explore credential lifecycle (conceptual, not automated)

I inspected the account-management/password-change interface. For the existing SSH-key account it required a new key rather than automatically generating and deploying it in that workflow. I did not complete either account push or automated credential rotation. I prioritized core PAM concepts over enterprise automation and did not verify all Community Edition/Enterprise Edition capabilities.

A complete key-rotation workflow would generate a fresh keypair, install the public key on the target using an authorized management identity, verify the new key, update the stored private key and passphrase in PAM through an approved interface, then remove the old public key once the new connection is proven. Ansible could orchestrate these activities, but it would need permissions on both the OS and PAM API, error handling, rollback and secret protection. The private key is not changed by the Linux account itself: SSH compares proof of possession of a client-side key against a public key on the server.

Automatic account push, approval-based JIT, AD integration, external vault integration, and rotation were discussed or deferred, not implemented.

**Result:** native SSH menu access, direct asset selection and token connection worked. Credential automation remains a future project.
