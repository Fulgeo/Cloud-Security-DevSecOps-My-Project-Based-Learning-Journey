# 01 — Private Subnet Connectivity, NAT and VPN Routes

[← Project overview](README.md) | [Next: JumpServer deployment →](02-jumpserver-deployment.md)

## Starting point

Project 01 already had a VPC, two subnets, an Internet Gateway, WireGuard and Unbound. The private subnet was reserved, with no internet path or workloads. Instead of starting again, I extended the same environment.

| Network | CIDR | Role |
|---|---|---|
| VPC | `10.10.0.0/16` | AWS network |
| Public subnet | `10.10.1.0/24` | VPN/NAT/DNS EC2 |
| Private subnet | `10.10.2.0/24` | PAM, Linux target, later Nessus |
| WireGuard | `10.20.0.0/24` | Separate routed VPN network |

## Why a NAT instance?

A private machine can have an IP such as `10.10.2.20` but cannot use that address as its public internet identity. NAT changes the source address of an outbound packet and tracks the translation so the response can return to the original machine.

SNAT explicitly specifies the translated source address. MASQUERADE uses the outgoing interface address automatically. In AWS, the VPN/NAT instance sends the packet from its private ENI address; the Internet Gateway performs the public IPv4 mapping. This was useful because the EC2 public address changes after stop/start.

A managed NAT Gateway would simplify operations and scaling, but the existing small VPN EC2 was sufficient for this learning workload. I chose a NAT instance to learn Linux forwarding and reduce lab cost. This creates a single point of failure.

## Step 1 — Inspect the VPN server

```bash
ip route
sysctl net.ipv4.ip_forward
sudo iptables -S
sudo iptables -t nat -S
sudo nft list ruleset
ip -br addr
```

Observed: `ens5` had `10.10.1.159/24`, `wg0` had `10.20.0.1/24`, the default route was via `10.10.1.1` and IP forwarding was already enabled. Initially all iptables chains were ACCEPT and there were no NAT rules. I did not need to reconfigure WireGuard or the existing DNS resolver.

## Step 2 — Route private-subnet traffic through the NAT instance

In EC2 networking, disable source/destination checking on the existing VPN/NAT instance so it can forward packets not addressed to itself.

In VPC route tables, check the actual subnet associations before editing. The public subnet must retain its default route to the Internet Gateway. The private subnet needs a separate associated route table; there cannot be two competing default routes for the same destination in one table.

| Associated subnet | Destination | Target |
|---|---|---|
| Public | `10.10.0.0/16` | local |
| Public | `0.0.0.0/0` | Internet Gateway |
| Private | `10.10.0.0/16` | local |
| Private | `0.0.0.0/0` | VPN/NAT EC2's ENI |
| Private | `10.20.0.0/24` | VPN/NAT EC2's ENI |

The last route was added for VPN-client return traffic. When I selected the NAT instance in the console, AWS displayed the ENI target after saving. This represents the network interface through which the instance forwards traffic; it is not a separate NAT device.

The NAT instance's SG must permit the relevant forwarded traffic from the private CIDR to TCP 80/443; its existing public UDP 51820 listener remains available. Keep private workload SGs restricted; no new public HTTP/SSH listener was needed.

## Step 3 — Configure Linux NAT and forwarding

Sanitized reproduction of the observed IPv4 rules on the VPN/NAT host (not the PAM host):

```bash
sudo iptables -t nat -A POSTROUTING -s 10.10.2.0/24 -o ens5 -j MASQUERADE
sudo iptables -A FORWARD -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
sudo iptables -A FORWARD -s 10.10.2.0/24 -i ens5 -o ens5 -p tcp --dport 80 -m conntrack --ctstate NEW -j ACCEPT
sudo iptables -A FORWARD -s 10.10.2.0/24 -i ens5 -o ens5 -p tcp --dport 443 -m conntrack --ctstate NEW -j ACCEPT
sudo iptables -P FORWARD DROP
sudo apt install iptables-persistent
sudo netfilter-persistent save
```

Review existing rules before reproducing; avoid duplicate rules or changing the policy on an active system before necessary allowances exist. `RELATED,ESTABLISHED` allows responses to tracked connections. Both ingress and egress can be `ens5` because the routed private traffic arrives and leaves through that same interface. The NAT rule is source-scoped, and the forwarding policy limits new private-subnet connections to web ports. The VPC resolver is available locally, not through this NAT path.

Observed `/etc/iptables/rules.v4` contained all three forwarding rules and the MASQUERADE rule; `netfilter-persistent.service` was enabled and active (exited). Initial service logs warned about missing rules files because the service started before the rules were saved; later save output included both IPv4 and IPv6 plugin hooks. A reboot persistence test for this new NAT configuration was not captured.

## Step 4 — Deploy and validate a private test instance

I created the Linux target with private address `10.10.2.20`, no public address, and the SSM management role. It later became the PAM and Nessus target. From the private machine:

```bash
ip -br addr
ip route
getent hosts google.com
curl -I --connect-timeout 10 https://www.google.com
curl --connect-timeout 10 https://checkip.amazonaws.com
```

Observed: private default route via `10.10.2.1`; DNS lookup succeeded; the HTTPS request returned HTTP/2 200. Both the VPN/NAT and target returned the same public IPv4 (omitted). On the VPN/NAT instance:

```text
POSTROUTING: 22 packets, 1320 bytes, MASQUERADE, source 10.10.2.0/24, out ens5
FORWARD:     22 packets, 1320 bytes, new TCP 443 accepted
FORWARD:     1618 packets, 410K bytes, RELATED/ESTABLISHED accepted
```

The same egress IP and increasing rule counters corroborated that the private instance was using the NAT host.

## Step 5 — Extend the split tunnel into the private subnet

Project 01 originally routed only `10.20.0.0/24` through WireGuard. I added the private subnet to the authorized clients' AllowedIPs:

```ini
# In the client Peer section
AllowedIPs = 10.20.0.0/24, 10.10.2.0/24
```

Each server-side peer still has its own tunnel identity, e.g. `AllowedIPs = 10.20.0.2/32` for Windows and `.3/32` for Android. A /32 is exactly one host; a /24 covers the subnet. Client routing and server peer ownership serve different purposes.

I first allowed ICMP from the Windows peer to the target and then added Android. I removed the wider initial `10.20.0.0/24` forwarding rule in favor of explicit /32 sources and validated reachability on both devices. Example of the final per-peer pattern:

```bash
sudo iptables -A FORWARD -i wg0 -o ens5 -s 10.20.0.2/32 -d 10.10.2.20/32 -p icmp --icmp-type echo-request -m conntrack --ctstate NEW -j ACCEPT
sudo iptables -A FORWARD -i wg0 -o ens5 -s 10.20.0.3/32 -d 10.10.2.20/32 -p icmp --icmp-type echo-request -m conntrack --ctstate NEW -j ACCEPT
sudo iptables -L FORWARD -n -v --line-numbers
sudo netfilter-persistent save
```

Use `iptables -D FORWARD <rule-number>` only after confirming the current rule numbers. Allow matching sources in the target SG; a routed VPN preserves the tunnel IP, so the destination SG must account for that original source. There is no MASQUERADE rule for inbound VPN-to-private traffic.

**Result:** private workloads can receive controlled connections from VPN peers and reach web services via the NAT instance. Normal client browsing still uses the client's own default internet route. This is the later extension of Project 01, not a change to its historical validation results.
