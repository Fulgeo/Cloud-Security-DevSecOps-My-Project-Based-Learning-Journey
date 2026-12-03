# 07 — Troubleshooting Diary: Mistakes, Evidence, Fixes and Uncertainty

[← Native SSH](06-native-ssh-and-credential-lifecycle.md) | [Next: validation and lessons →](08-validation-and-lessons.md)

## Incident 1 — Conflicting default route

**Symptom:** the AWS console rejected a new instance-target default route because an Internet Gateway default route already existed.

**Investigation:** check which route table was associated with the private subnet, rather than editing the public route table.

**Fix and validation:** associated a distinct private table; left the public default route to the IGW; set private `0.0.0.0/0` and VPN subnet route to the NAT ENI. Private HTTPS succeeded and NAT/forwarding counters increased.

## Incident 2 — Persistence service warnings

**Symptom:** `netfilter-persistent` was active (exited) but logs warned about missing IPv4/IPv6 rules.

**Evidence:** service start preceded creation of the saved rules. `/etc/iptables/rules.v4` later held our rules and `netfilter-persistent save` called both plugins.

**Lesson:** active service state is not proof of loaded/saved rules. Verify actual rules and save output. A new NAT reboot test remains unrecorded.

## Incident 3 — Windows WireGuard tunnel active but PAM inaccessible

**Symptom:** Android could reach PAM; Windows could not ping the VPN endpoint. Server capture on `ens5` showed a WireGuard initiation, response and a subsequent small UDP packet:

```text
UDP length 148 (incoming to 51820)
UDP length 92  (response from 51820)
UDP length 32  (incoming)
```

Public endpoint addresses omitted.

**Investigation:** instead of repeating a `wg show` command that had been problematic in the previous lab, inspect packet capture and the Windows route:

```powershell
Find-NetRoute -RemoteIPAddress 10.20.0.1
Get-NetAdapter
Get-NetRoute -InterfaceAlias client1-windows
```

Windows initially selected its mobile USB Ethernet default route, not WireGuard. The WireGuard adapter was up but its routes showed `10.0.0.0/24` rather than `10.20.0.0/24`.

**Fix:** correct the client AllowedIPs to the real tunnel and private networks. `10.0.0.0/24` does not contain `10.20.0.1`. Subsequent Windows browser login succeeded.

**Lesson:** handshake traffic is not proof that application packets follow the right route.

## Incident 4 — Target SSH denied

**Symptom:** `Permission denied (publickey)`.

**Evidence:** SSH journal entries showed attempts sourced from `10.10.2.20`, the target itself.

```bash
sudo journalctl -u ssh.service --since "10 minutes ago" --no-pager
```

**Fix:** perform the key test from the PAM server toward the target, not from target to PAM. Validate public-key placement and account name. A second error (`incorrect passphrase supplied to decrypt private key`) was resolved by entering the correct encrypted-key passphrase.

## Incident 5 — Web terminal unresponsive in Chrome

**Symptom:** terminal and other Luna actions appeared frozen; VPN pings were approximately 349–404 ms.

**Evidence:** `docker stats --no-stream` showed low CPU usage and modest RAM usage by each container (Core ~539 MiB, Celery ~774 MiB). Chrome console displayed slow-network font fallback, empty password and injected HTTP-config/custom-URL message warnings. Turning off throttling / disabling DevTools cache did not provide a durable fix.

**Fix:** the same workflow worked in Microsoft Edge.

**Lesson:** isolate browser behavior from server load and network conditions. High latency was observed, but neither CPU shortage nor a specific Chrome extension was proven as the root cause.

## Incident 6 — Command filter grouping

**Symptom:** a rejected single `whoami` command succeeded when pasted in a multi-line input.

**Evidence:** the command log appeared to group later lines as the reply to the first command.

**Status:** limitation documented; no parser fix or comprehensive command-control security test. OS permissions remain the real privilege boundary.

## Incident 7 — Wizard token rejected

**Symptom:** token-format SSH connection failed repeatedly with password/publickey denial, while the identity/account/asset format succeeded.

**Evidence:** KoKo logged token authentication failures, then accepted the engineer password from the VPN source, stored a new target SSH client, and initialized command/replay recording.

```bash
sudo docker logs --since 15m jms_koko
```

**Fix:** use the generated token credential with right-click paste; success followed. Exact cause of Ctrl+V behavior was not independently proven.

## Investigation pattern

```mermaid
flowchart TD
    A["Observe failure"] --> B["Check route, SG, forwarding and listener"]
    B --> C["Inspect application and target logs"]
    C --> D["Test one hypothesis"]
    D --> E{"Validation passed?"}
    E -->|Yes| F["Preserve evidence and record fix"]
    E -->|No| G["Rollback or refine hypothesis"]
    G --> B
```
