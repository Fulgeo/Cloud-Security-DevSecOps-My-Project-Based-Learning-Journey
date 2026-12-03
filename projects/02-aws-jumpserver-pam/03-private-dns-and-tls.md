# 03 — Private DNS, PKI, HTTPS and VPN Access

[← Deployment](02-jumpserver-deployment.md) | [Next: identities and assets →](04-identities-assets-and-access.md)

## Step 1 — Add a private DNS name

I reused Unbound on the VPN server. It already listened on localhost and the WireGuard tunnel IP, accepting only localhost and the VPN subnet. The additional lab A record provided `pam.lab.test → 10.10.2.10`; `.test` is used only inside the lab.

Example of a local record in an Unbound configuration fragment:

```conf
server:
    local-zone: "lab.test." static
    local-data: "pam.lab.test. IN A 10.10.2.10"
```

Add the record to the existing local zone rather than replacing existing resolver settings. Verify and reload:

```bash
sudo unbound-checkconf
sudo systemctl restart unbound
```

From Windows connected to the VPN:

```powershell
nslookup pam.lab.test 10.20.0.1
Test-NetConnection pam.lab.test -Port 443
```

## Step 2 — Build a lab PKI

I created a private root CA, a separate server key and a signed certificate for `pam.lab.test`. The CA private key is used to sign certificates; the CA public certificate is distributed as a trust anchor. The web server keeps its own private key and proves possession during TLS. The certificate binds the server identity to its public key. A client verifies the certificate chain, hostname, validity period and other checks rather than asking for the CA private key.

The following OpenSSL commands are a reproducible equivalent of the lab procedure; exact original filenames were not retained. Run in a protected directory on the CA host, using fresh keys. The CA key is intentionally encrypted and OpenSSL prompts for its PEM passphrase.

```bash
umask 077
mkdir -p ~/lab-pki && cd ~/lab-pki
openssl genrsa -aes256 -out lab-root-ca.key 4096
openssl req -x509 -new -sha256 -days 3650 \
  -key lab-root-ca.key -out lab-root-ca.crt \
  -subj '/CN=Lab Root CA' \
  -addext 'basicConstraints=critical,CA:TRUE,pathlen:0' \
  -addext 'keyUsage=critical,keyCertSign,cRLSign'
openssl genrsa -out pam.lab.test.key 3072
openssl req -new -key pam.lab.test.key -out pam.lab.test.csr \
  -subj '/CN=pam.lab.test'
cat > pam.ext <<'EXT'
basicConstraints=critical,CA:FALSE
keyUsage=critical,digitalSignature,keyEncipherment
extendedKeyUsage=serverAuth
subjectAltName=DNS:pam.lab.test
EXT
openssl x509 -req -in pam.lab.test.csr \
  -CA lab-root-ca.crt -CAkey lab-root-ca.key -CAcreateserial \
  -out pam.lab.test.crt -days 365 -sha256 -extfile pam.ext
openssl verify -CAfile lab-root-ca.crt pam.lab.test.crt
openssl x509 -in pam.lab.test.crt -noout -subject -issuer -dates -ext subjectAltName
```

The CA passphrase is not the JumpServer user password. A public enterprise CA already trusted through a browser/OS root store can issue certificates without each user manually trusting a new root. A private lab CA is absent from that trust store by default, so a browser warns unless it is imported. Clicking through a warning is not equivalent to establishing trust.

## Step 3 — Configure HTTPS in JumpServer

The installer exposed `./jmsctl.sh config ssl`. I configured HTTPS on 443 for `pam.lab.test` using the signed server certificate and corresponding server private key. The installer manages its nginx certificate location under the JumpServer config directory. Relevant settings include `HTTPS_PORT`, `SERVER_NAME`, `SSL_CERTIFICATE`, `SSL_CERTIFICATE_KEY`, and the allowed domain setting. Exact final certificate paths were not recorded here.

```bash
cd /opt/jumpserver-installer-v4.10.22
sudo ./jmsctl.sh config ssl
sudo ./jmsctl.sh restart
```

Only the web server's certificate and private key are needed by nginx. Do not copy the CA private key into the web service's certificate directory. The lab CA key was generated during the exercise; isolating it offline and testing certificate renewal are future hardening tasks.

## Step 4 — Permit VPN-only access

The intended data path is client `wg0` → VPN Linux forwarding → PAM EC2 SG → HTTPS listener. I allowed TCP 443 from the authorized Windows and Android VPN /32 addresses in both the forwarding rules and PAM SG. Example for one peer:

```bash
sudo iptables -A FORWARD -i wg0 -o ens5 -s 10.20.0.2/32 \
  -d 10.10.2.10/32 -p tcp --dport 443 -m conntrack --ctstate NEW -j ACCEPT
sudo netfilter-persistent save
```

Repeat only for approved peers, and verify their server-side peer entries, private return route and SG. No public ingress 443 was added to the VPN server, because it forwards the tunneled traffic rather than hosting the web application directly.

## Step 5 — Trust and validate from clients

I reached the HTTPS login page on Android and Windows. I imported only the CA public certificate into the participating client's trusted root store; I did not import the CA private key. Windows initially had a routing issue, diagnosed in the [troubleshooting diary](07-troubleshooting-diary.md).

Once the login page was available, I changed the initial administrator password and enabled MFA. The private CA secures the HTTPS connection, WireGuard controls connectivity, and JumpServer authenticates the user; these are separate layers.

**Result:** private DNS, VPN routing, HTTPS and the administrator login worked. Certificate revocation, renewal, and mobile app-specific trust beyond the tested browser remain outside this lab.
