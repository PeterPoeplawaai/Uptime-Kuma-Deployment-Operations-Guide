# Uptime Kuma Deployment & Operations Guide (OCI ARM64)

A complete guide to deploying **Uptime Kuma (v2)** via Docker Compose on an Oracle Cloud Infrastructure (OCI) ARM64 instance bound to a private VPN interface, along with host monitoring, OS service/resource checks, desktop integration, and Microsoft Teams / Bark alerting.

![Uptime Kuma Banner](banner-uptime-kuma.png)

## Index

1. [Installation via Docker Compose (Including Alternative Port)](#1-installation-via-docker-compose-including-alternative-port)
   * [Prerequisites & Directory Setup](#prerequisites--directory-setup)
   * [Docker Compose Configuration (Port 3002)](#docker-compose-configuration-port-3002)
   * [Start & Firewall Configuration](#start--firewall-configuration)
   * [Optional: Reverse Proxy (Caddy)](#optional-reverse-proxy-caddy)
2. [Adding the Local Docker Host to Uptime Kuma](#2-adding-the-local-docker-host-to-uptime-kuma)
   * [Mount the Docker Socket](#mount-the-docker-socket)
   * [Configure in the Web UI](#configure-in-the-web-ui)
3. [Monitoring Windows & Linux Services and Resources](#3-monitoring-windows--linux-services-and-resources)
   * [Linux Services & System Resources (`systemd` / Cron)](#linux-services--system-resources-systemd--cron)
   * [Windows Services & System Resources (PowerShell)](#windows-services--system-resources-powershell)
4. [Connecting Uptime Kuma to Nagstamon](#4-connecting-uptime-kuma-to-nagstamon)
   * [Bridge via Prometheus & Alertmanager](#bridge-via-prometheus--alertmanager)
5. [Installing as a Standalone Desktop App with Native Notifications](#5-installing-as-a-standalone-desktop-app-with-native-notifications)
   * [Install as a PWA (Edge / Chrome)](#install-as-a-pwa-edge--chrome)
   * [Enable Native Windows Desktop Notifications](#enable-native-windows-desktop-notifications)
6. [Sending Alerts to Microsoft Teams & Self-Hosted Bark](#6-sending-alerts-to-microsoft-teams--self-hosted-bark)
   * [Microsoft Teams Alerts](#microsoft-teams-alerts)
   * [Self-Hosted Bark Push Alerts (iOS)](#self-hosted-bark-push-alerts-ios)

## 1. Installation via Docker Compose (Including Alternative Port)

Uptime Kuma v2 uses the multi-arch `louislam/uptime-kuma:2` image (natively supporting `linux/arm64`). Inside the container, Uptime Kuma always listens on port `3001`, while the host port can be mapped to an alternative port such as **`3002`** to avoid conflicts with existing services on `3001`.

### Prerequisites & Directory Setup

Verify Docker is available and create a persistent directory on local block storage (required for SQLite POSIX file-locking):

```bash
docker --version && docker compose version
sudo install -d -o "$USER" -g "$USER" /opt/uptime-kuma
mkdir -p /opt/uptime-kuma/data
cd /opt/uptime-kuma
```

### Docker Compose Configuration (Port 3002)

Bind Uptime Kuma strictly to your private VPN interface IP (e.g., `10.0.0.10`) so it remains unreachable from the public internet without needing public OCI VCN Security List rules:

```yaml
# /opt/uptime-kuma/compose.yaml
services:
  uptime-kuma:
    image: louislam/uptime-kuma:2
    container_name: uptime-kuma
    restart: unless-stopped
    ports:
      # Maps host port 3002 on your VPN IP to container port 3001
      - "10.0.0.10:3002:3001"
    volumes:
      - ./data:/app/data
```

> **Why `3002:3001` instead of `3002:3002`?**
>
> Uptime Kuma hardcodes its internal listener to `3001`. Mapping `10.0.0.10:3002:3001` exposes port `3002` on your host while forwarding traffic to `3001` inside the container. (To change the internal port itself, you would need to set `UPTIME_KUMA_PORT=3002` in `environment:`.)

### Start & Firewall Configuration

Launch the container and verify the listening socket:

```bash
docker compose up -d
ss -tlnp | grep 3002
```

If your host firewall (`ufw` or `iptables`) restricts traffic on your WireGuard/AmneziaWG interface (`wg0`), allow TCP `3002` from your VPN subnet:

```bash
# UFW
sudo ufw allow in on wg0 to 10.0.0.10 port 3002 proto tcp

# Or raw iptables
sudo iptables -I INPUT -i wg0 -d 10.0.0.10 -p tcp --dport 3002 -j ACCEPT
```

Open `http://10.0.0.10:3002` in your browser while connected to the VPN, select **SQLite** as the database backend, create your admin account, and enable 2FA under **Settings → Security**.

### Optional: Reverse Proxy (Caddy)

Uptime Kuma relies on Socket.IO WebSockets. If routing via a local reverse proxy (bind Uptime Kuma to `127.0.0.1:3002:3001`), Caddy handles WebSockets automatically:

```caddyfile
status.internal.yourdomain.tld {
    reverse_proxy 127.0.0.1:3002
}
```

## 2. Adding the Local Docker Host to Uptime Kuma

To monitor the health and running state of Docker containers on the same host Uptime Kuma runs on, mount the host's Docker socket in read-only mode.

> **Security Note:** Access to `/var/run/docker.sock` grants high-privilege visibility/control over the Docker daemon. Only mount it on trusted hosts.

### Mount the Docker Socket

Update `/opt/uptime-kuma/compose.yaml` and recreate the container:

```yaml
services:
  uptime-kuma:
    image: louislam/uptime-kuma:2
    container_name: uptime-kuma
    restart: unless-stopped
    ports:
      - "10.0.0.10:3002:3001"
    volumes:
      - ./data:/app/data
      - /var/run/docker.sock:/var/run/docker.sock:ro
```

Apply the change:

```bash
cd /opt/uptime-kuma
docker compose up -d
```

### Configure in the Web UI

1. In Uptime Kuma, go to **Settings → Docker Hosts → Setup Docker Host** (or click **`+`** next to Docker Host when creating a **Docker Container** monitor).
2. Fill in the fields:
   * **Friendly Name:** `OCI ARM64 Host`
   * **Connection Type:** `Socket`
   * **Docker Daemon:** `/var/run/docker.sock`
3. Click **Test** to verify connectivity, then click **Save**.
4. Create a new monitor with **Monitor Type** set to **Docker Container**, select your Docker Host, and choose the container name/ID to watch.

## 3. Monitoring Windows & Linux Services and Resources

Uptime Kuma does not perform agentless WMI/WinRM or SSH checks natively. For services without a network port—or for OS resource thresholds (CPU, RAM, Disk)—use Uptime Kuma **Push Monitors** paired with lightweight scheduled scripts.

### Linux Services & System Resources (`systemd` / Cron)

1. In Uptime Kuma, create a **Push** monitor, set the **Heartbeat Interval** (e.g., `60` seconds), and copy the generated Push URL.
2. Create a health-check script at `/usr/local/bin/kuma-health-push.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

PUSH_URL="http://10.0.0.10:3002/api/push/<YOUR_TOKEN>"
SERVICE="wg-quick@wg0"
DISK_THRESHOLD=90
MEM_THRESHOLD=90

# 1. Check systemd service
if ! systemctl is-active --quiet "$SERVICE"; then
  curl -fsS "${PUSH_URL}?status=down&msg=Service+${SERVICE}+inactive" >/dev/null
  exit 0
fi

# 2. Check root disk usage (%)
DISK_USED=$(df -P / | awk 'NR==2 {gsub("%",""); print $5}')
if [ "$DISK_USED" -ge "$DISK_THRESHOLD" ]; then
  curl -fsS "${PUSH_URL}?status=down&msg=Disk+usage+${DISK_USED}%25" >/dev/null
  exit 0
fi

# 3. Check RAM usage (%)
MEM_USED=$(free | awk '/Mem:/ {printf("%.0f", $3/$2 * 100)}')
if [ "$MEM_USED" -ge "$MEM_THRESHOLD" ]; then
  curl -fsS "${PUSH_URL}?status=down&msg=RAM+usage+${MEM_USED}%25" >/dev/null
  exit 0
fi

# Report healthy + response metric
curl -fsS "${PUSH_URL}?status=up&msg=OK+(Disk:${DISK_USED}%25+RAM:${MEM_USED}%25)&ping=${MEM_USED}" >/dev/null
```

3. Make it executable and schedule it every minute via `crontab -e`:

```bash
sudo chmod +x /usr/local/bin/kuma-health-push.sh
# Add to crontab:
* * * * * /usr/local/bin/kuma-health-push.sh
```

*(Tip: Community agents like **UptimeKuma Agent** or **Uptime Kuma Push Agent** can also automate systemd/resource reporting without custom shell scripts.)*

### Windows Services & System Resources (PowerShell)

1. Create a **Push** monitor in Uptime Kuma and copy its Push URL.
2. Save the following script as `C:\Scripts\Kuma-HealthPush.ps1`:

```powershell
$PushUrl = "http://10.0.0.10:3002/api/push/<YOUR_TOKEN>"
$ServiceName = "Spooler"
$DiskThresholdPct = 90
$MemThresholdPct = 90

try {
    # 1. Check Windows Service
    $svc = Get-Service -Name $ServiceName -ErrorAction Stop
    if ($svc.Status -ne 'Running') {
        Invoke-RestMethod -Uri "$PushUrl`?status=down&msg=Service+$ServiceName+is+$($svc.Status)" -TimeoutSec 10 | Out-Null
        exit
    }

    # 2. Check C: Drive Disk Usage
    $disk = Get-CimInstance Win32_LogicalDisk -Filter "DeviceID='C:'"
    $diskUsedPct = [math]::Round((($disk.Size - $disk.FreeSpace) / $disk.Size) * 100, 0)
    if ($diskUsedPct -ge $DiskThresholdPct) {
        Invoke-RestMethod -Uri "$PushUrl`?status=down&msg=Disk+C+at+$diskUsedPct%25" -TimeoutSec 10 | Out-Null
        exit
    }

    # 3. Check Memory Usage
    $os = Get-CimInstance Win32_OperatingSystem
    $memUsedPct = [math]::Round((($os.TotalVisibleMemorySize - $os.FreePhysicalMemory) / $os.TotalVisibleMemorySize) * 100, 0)
    if ($memUsedPct -ge $MemThresholdPct) {
        Invoke-RestMethod -Uri "$PushUrl`?status=down&msg=RAM+at+$memUsedPct%25" -TimeoutSec 10 | Out-Null
        exit
    }

    # Report Healthy
    $msg = [uri]::EscapeDataString("OK (Disk:${diskUsedPct}% RAM:${memUsedPct}%)")
    Invoke-RestMethod -Uri "$PushUrl`?status=up&msg=$msg&ping=$memUsedPct" -TimeoutSec 10 | Out-Null
}
catch {
    # Missed heartbeat triggers Down alert automatically
}
```

3. Register a Windows Scheduled Task (run as `SYSTEM` every 1 minute):

```powershell
$Action = New-ScheduledTaskAction -Execute "powershell.exe" -Argument "-NoProfile -ExecutionPolicy Bypass -File C:\Scripts\Kuma-HealthPush.ps1"
$Trigger = New-ScheduledTaskTrigger -Once -At (Get-Date) -RepetitionInterval (New-TimeSpan -Minutes 1)
Register-ScheduledTask -TaskName "UptimeKumaHealthPush" -Action $Action -Trigger $Trigger -User "SYSTEM" -RunLevel Highest -Force
```

## 4. Connecting Uptime Kuma to Nagstamon

**Nagstamon** does not support Uptime Kuma's Socket.IO protocol natively, but it **does** natively support **Prometheus Alertmanager**. You can bridge Uptime Kuma into Nagstamon by scraping Uptime Kuma's `/metrics` endpoint with Prometheus and forwarding alerts to Alertmanager.

### Bridge via Prometheus & Alertmanager

1. **Create an API Key in Uptime Kuma:**
   Go to **Settings → API Keys → Add API Key**, generate a key (`uk1_...`), and note it down.
2. **Add Prometheus and Alertmanager** to your internal monitoring stack:

```yaml
# prometheus.yml
global:
  scrape_interval: 30s

alerting:
  alertmanagers:
    - static_configs:
        - targets: ["alertmanager:9093"]

rule_files:
  - /etc/prometheus/alert_rules.yml

scrape_configs:
  - job_name: "uptime-kuma"
    metrics_path: /metrics
    basic_auth:
      username: ""
      password: "uk1_YOUR_API_KEY_HERE"
    static_configs:
      - targets: ["10.0.0.10:3002"]
```

```yaml
# alert_rules.yml
groups:
  - name: uptime_kuma_alerts
    rules:
      - alert: UptimeKumaMonitorDown
        expr: monitor_status == 0
        for: 30s
        labels:
          severity: critical
        annotations:
          summary: "Monitor Down: {{ $labels.monitor_name }}"
          description: "{{ $labels.monitor_name }} ({{ $labels.monitor_url }}) is reporting DOWN."
```

3. **Add Alertmanager to Nagstamon:**
   * Open **Nagstamon → Settings → Servers → New server**.
   * Set **Monitor type** to `Prometheus Alertmanager`.
   * Set **Monitor URL** to your Alertmanager URL (e.g., `http://10.0.0.10:9093`).
   * Save—any Uptime Kuma monitor in `DOWN` state will now appear in your Nagstamon status bar alongside Checkmk/Nagios hosts.

## 5. Installing as a Standalone Desktop App with Native Notifications

### Install as a PWA (Edge / Chrome)

1. Connect to your VPN and open `http://10.0.0.10:3002`.
2. **Microsoft Edge:** Click **`...` (Settings and more) → Apps → Install this site as an app**, name it `Uptime Kuma`, and click **Install**.
3. **Google Chrome:** Click **`⋮` → Cast, save, and share → Install page as app...** and click **Install**.
4. *(Optional Auto-Start)* Open `edge://apps` or `chrome://apps`, right-click **Uptime Kuma**, and enable **Start app when you sign in** and **Pin to taskbar**.

### Enable Native Windows Desktop Notifications

Because Uptime Kuma does not emit browser Web Push notifications directly, pair the standalone app with one of these two methods:

* **Option A — `KumaBar` Browser Extension (Lightweight):**
  1. Generate an API key in Uptime Kuma (**Settings → API Keys**).
  2. Install the **KumaBar** extension in Edge or Chrome.
  3. Enter `http://10.0.0.10:3002` and your `uk1_...` API key in KumaBar's settings. It polls `/metrics`, displays a live down-monitor badge count, and triggers native Windows Action Center popups on status changes.
* **Option B — `ntfy` / `Gotify` Push Bridge:**
  1. Configure an **ntfy** or **Gotify** notification provider in Uptime Kuma (**Settings → Notifications**).
  2. Keep the `ntfy` web app open or installed as a PWA—it uses native browser Web Push to trigger Windows toast notifications even when the Uptime Kuma window is closed.
* **Verify Windows OS Settings:** Ensure **Windows Settings → System → Notifications** is enabled for Microsoft Edge / Google Chrome.

## 6. Sending Alerts to Microsoft Teams & Self-Hosted Bark

### Microsoft Teams Alerts

Microsoft retired legacy Office 365 Connectors in favor of **Power Automate Workflows** webhooks. Uptime Kuma natively supports the **Microsoft Teams** notification provider using Workflow webhook URLs.

#### Create a Teams Workflow Webhook

1. Open **Microsoft Teams** and navigate to the target channel.
2. Click **`...` (More options)** next to the channel name → **Workflows** (or **Manage channel → Edit → Connectors/Workflows**).
3. Search for and select **"Post to a channel when a webhook request is received"**.
4. Name the workflow (e.g., `Uptime Kuma Alerts`), confirm the **Team** and **Channel**, and click **Add workflow**.
5. Copy the generated HTTP POST **Webhook URL**.

#### Configure Uptime Kuma Notification

1. In Uptime Kuma, go to **Settings → Notifications → Setup Notification**.
2. Select **Microsoft Teams** as the **Notification Type**.
3. Enter a **Friendly Name** (e.g., `Teams Ops Channel`).
4. Paste the copied workflow URL into **Webhook URL**.
5. *(Optional)* Toggle **Default enabled** so new monitors automatically notify Teams, and toggle **Apply on all existing monitors** if desired.
6. Click **Test** to verify an Adaptive Card alert posts to your Teams channel, then click **Save**.

---

### Self-Hosted Bark Push Alerts (iOS)

**Bark** is an open-source, self-hosted push notification server (`finb/bark-server`, natively supporting `linux/arm64`) that delivers instant Apple Push Notification service (APNs) alerts to iOS/iPadOS devices without exposing your Uptime Kuma instance to the public internet.

#### 1. Deploy Bark Server (Optional Docker Compose)

If you have not yet deployed `bark-server` on your OCI instance, add it to your stack:

```yaml
services:
  bark-server:
    image: finab/bark-server:latest
    container_name: bark-server
    restart: unless-stopped
    ports:
      # Expose publicly (or via reverse proxy with HTTPS) so the iOS app can register
      - "8080:8080"
    volumes:
      - /opt/bark/data:/data
```

> **Network Note:** Your iOS device only needs to reach `bark-server` when registering its APNs device key (or over VPN). Once registered, `bark-server` pushes notifications outbound to Apple's APNs servers (`api.push.apple.com`), and Uptime Kuma can push to `bark-server` locally via `http://127.0.0.1:8080` or its container/VPN IP.

#### 2. Register Your iOS Device

1. Install **Bark** from the iOS App Store.
2. Open the app, tap **`+`** in the top-right corner, and enter your self-hosted Bark server URL (e.g., `https://bark.yourdomain.tld` or `http://10.0.0.10:8080`).
3. Copy the generated **Bark Endpoint URL** containing your unique device key:
   ```text
   https://bark.yourdomain.tld/<YOUR_DEVICE_KEY>
   ```

#### 3. Configure Bark in Uptime Kuma

Uptime Kuma has a built-in **Bark** notification provider:

1. In Uptime Kuma, navigate to **Settings → Notifications → Setup Notification**.
2. Select **Bark** as the **Notification Type**.
3. Fill in the configuration fields:
   * **Friendly Name:** `iPhone Bark Alerts`
   * **Bark Endpoint:** Paste your full Bark server URL **including the device key** (e.g., `http://10.0.0.10:8080/<YOUR_DEVICE_KEY>` or `https://bark.yourdomain.tld/<YOUR_DEVICE_KEY>`—do **not** add a trailing slash or `/push`).
   * **Group:** `UptimeKuma` *(groups all monitor notifications cleanly in the Bark iOS app)*
   * **Sound:** Choose an alert tone (e.g., `alarm` or `bell`)
4. *(Optional)* Toggle **Default enabled** and **Apply on all existing monitors**.
5. Click **Test** to verify a push notification arrives on your iPhone, then click **Save**.
