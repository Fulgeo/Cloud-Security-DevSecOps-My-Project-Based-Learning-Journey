# 02 — EC2 Preparation, Docker and JumpServer Deployment

[← Private networking](01-private-networking-and-nat.md) | [Next: private DNS and TLS →](03-private-dns-and-tls.md)

## Step 1 — Select an affordable instance

The original plan considered a larger compute instance, but it was not eligible under my AWS free account plan. I chose the available `m7i-flex.large` with 2 vCPU and 8 GiB RAM, Ubuntu Server 24.04 LTS, 60 GiB root storage, private IP `10.10.2.10`. I kept Nessus separate instead of provisioning one large shared container host. I did not add Portainer: JumpServer's own installer and Docker CLI were sufficient.

EC2 launch checklist: private subnet `10.10.2.0/24`, no public IP, IAM instance profile with `AmazonSSMManagedInstanceCore`, PAM-specific SG, and sufficient disk capacity. Connect through Session Manager. Actual free-plan eligibility and ongoing EC2/EBS costs depend on the account; this is not a promise of free hosting.

## Step 2 — Prepare resources

```bash
free -h
swapon --show
df -h /
nproc
uptime
```

Initial output: 7.6 GiB usable RAM, no swap, 58 GiB filesystem with 55 GiB available, 2 CPUs. I created a 4 GiB swapfile and configured low swappiness. Reproducible example (check that the path does not exist before creating it):

```bash
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
echo 'vm.swappiness=10' | sudo tee /etc/sysctl.d/99-swap.conf
sudo sysctl --system
```

Afterward: 4 GiB swap available, 0 B used, swappiness 10, 51 GiB root free. Swap is a fallback for memory pressure, not equivalent to RAM.

## Step 3 — Install Docker and obtain the pinned installer

I installed Docker Engine and the Compose plugin; verified the runtime with the hello-world container. The following is the equivalent signed-repository installation procedure for Ubuntu (check the vendor instructions and release support before reusing it; the exact original installation command sequence was not retained):

```bash
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
. /etc/os-release
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu ${UBUNTU_CODENAME:-$VERSION_CODENAME} stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list >/dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
sudo docker version
sudo docker compose version
sudo docker run --rm hello-world
```

Reference: [Docker installation instructions for Ubuntu](https://docs.docker.com/engine/install/ubuntu/). I performed administrative actions via SSM/root rather than granting a human user permanent Docker group privileges. Docker socket access is effectively root-equivalent.

I inspected available JumpServer releases and selected `v4.10.22`. The official release installer was extracted under `/opt/jumpserver-installer-v4.10.22`. Reference: [JumpServer installer releases](https://github.com/jumpserver/installer/releases). Review the installer and verify the release before running as root.

```bash
cd /opt/jumpserver-installer-v4.10.22
ls -lah
find . -maxdepth 2 -type f | sort
cat scripts/4_install_jumpserver.sh
grep -RnE 'CONFIG_FILE=|CONFIG_DIR=|LION_ENABLED|CHEN_ENABLED|config-example.txt' scripts/
docker network ls
ip route
```

This review showed that the installer copies the sample config, installs/configures Docker and JumpServer, loads images, initializes the database and prints management commands. I checked for existing Docker daemon configuration (none) and network conflicts. The default Docker bridge was `172.17.0.0/16`, separate from the AWS and VPN networks.

## Step 4 — Configure the minimal edition

The installer stores configuration in `/opt/jumpserver/config/config.txt`. The nonsecret settings verified after installation:

```ini
VOLUME_DIR=/data/jumpserver
LOG_LEVEL=INFO
DOCKER_SUBNET=192.168.250.0/24
DB_ENGINE=postgresql
DOMAINS=pam.lab.test:80
LION_ENABLED=0
CHEN_ENABLED=0
TZ=Asia/Jakarta
```

This was the initial HTTP setup, before switching to HTTPS. I chose internal PostgreSQL and Redis, disabled Lion and Chen, and let the installer generate the secret values. Persistent application state is in `/data/jumpserver`. I did not publish the full config because it can contain database credentials, secret keys and bootstrap tokens.

Run the installer from its directory (installer subcommands were inspected in the lab):

```bash
sudo ./jmsctl.sh install
sudo ./jmsctl.sh start
```

The installer creates containers and runs migrations. Wait until initialization completes; database or Redis starting before Core is ready is not automatically an error.

## Step 5 — Validate the deployment

```bash
docker images
docker ps -a
docker stats --no-stream
free -h
df -h /
curl -I -H 'Host: pam.lab.test' http://127.0.0.1
```

Observed images:

| Image | Tag |
|---|---|
| jumpserver/core | v4.10.22-ce |
| jumpserver/koko | v4.10.22-ce |
| jumpserver/web | v4.10.22-ce |
| postgres | 16.16-bookworm |
| redis | 7.4.12-bookworm |

PostgreSQL and Redis reported healthy during installation. After startup the running application containers included `jms_postgresql`, `jms_redis`, `jms_core`, `jms_web`, `jms_celery` and `jms_koko`. The localhost HTTP test returned `HTTP/1.1 200 OK` from nginx. Disk used about 9.9 GiB during setup. A later snapshot showed idle CPU and approximately 5.6 GiB available memory with swap unused.

A CPU bottleneck could delay database queries, background jobs or terminal responsiveness, but this snapshot did not indicate exhaustion. I moved on once the application was running, rather than repeating diagnostics.

**Result:** JumpServer Community Edition was deployed and responsive locally. The next step was to make the interface available safely over the private VPN with HTTPS.
