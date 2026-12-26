# Reef Setup: Your Private AI Server

The reef is the machine that runs AI models and serves them to every device on your network. For hardware recommendations, see [builds/](../builds/).

## Prerequisites

- A machine with 16GB+ RAM (see [builds/](../builds/) for options)
- macOS, Linux, or Windows (with WSL2) on the reef machine
- A local network (Wi-Fi or Ethernet) shared by your client devices

## Step 1: Install Ollama

Ollama downloads, runs, and serves AI models over an API.

**macOS / Linux:**
```bash
curl -fsSL https://ollama.com/install.sh | sh
```

**Windows (via WSL2):**
Install WSL2 first (`wsl --install` from PowerShell), then run the Linux install inside the WSL terminal.

Verify: `ollama --version`

## Step 2: Pull a Model

Pick a model that fits your RAM:

| RAM | Recommended Model | Command |
|-----|-------------------|---------|
| 16GB | Llama 3.1 8B | `ollama pull llama3.1:8b` |
| 24-32GB | Gemma 3 12B | `ollama pull gemma3:12b` |
| 64GB+ | Mistral Small 3.1 24B | `ollama pull mistral-small3.1:24b` |

Test locally: `ollama run llama3.1:8b "What is the capital of Texas?"`

## Step 3: Open Ollama to the Network

By default Ollama only listens on localhost. Set the host to `0.0.0.0` to allow LAN access.

**macOS (launchd):**
```bash
launchctl setenv OLLAMA_HOST "0.0.0.0"
```
Restart Ollama (quit from the menu bar and reopen).

**Linux (systemd):**
```bash
sudo systemctl edit ollama
# Add: [Service]
# Environment="OLLAMA_HOST=0.0.0.0"
sudo systemctl daemon-reload && sudo systemctl restart ollama
```

**Verify from another device:**
```bash
curl http://[REEF-IP]:11434/api/tags
```
Replace `[REEF-IP]` with the reef's local IP. You should see JSON listing your models.

## Step 4: Install Open WebUI

Open WebUI gives every person their own account, chat history, and model access through a browser.

**Docker (recommended):**
```bash
docker run -d \
  --name open-webui \
  --restart always \
  -p 3000:8080 \
  -e OLLAMA_BASE_URL=http://host.docker.internal:11434 \
  -e WEBUI_SECRET_KEY_FILE=/app/backend/data/.webui_secret_key \
  -v open-webui:/app/backend/data \
  ghcr.io/open-webui/open-webui:v0.14.3
```

The `WEBUI_SECRET_KEY_FILE` line keeps the sign-in secret in the data volume, so recreating the container does not replace it.

On Linux hosts (not Docker Desktop), replace `host.docker.internal` with `172.17.0.1` or the host's LAN IP.

**Without Docker:**

Use a dedicated Python 3.11 or 3.12 environment. The [current Open WebUI quick start](https://docs.openwebui.com/getting-started/quick-start/) supports these lines; the newest Python release is not necessarily compatible. Check the package's Python requirements again when upgrading.

```bash
pip install open-webui==0.14.3
open-webui serve --host 0.0.0.0 --port 3000
```

## Step 5: First Login

From any device on the network, open a browser:
```
http://[REEF-IP]:3000
```

The first person to sign up becomes admin. Open WebUI then turns new signups off.

Add everyone else in one of two ways, described in [multi-user setup](multi-user.md):

- Create their accounts under **Settings > Users**.
- Turn on **New Sign Ups** under **Settings > Authentication**, then approve each "pending" account.

New models are private to the admin. Before anyone else can chat, open **Settings > Models**, edit a model, choose **Access**, and grant it to a group or make it public.

That is it. Your reef is live.

## Step 6: Concurrency (Optional)

For 2-6 users, enable parallel processing:
```bash
# macOS
launchctl setenv OLLAMA_NUM_PARALLEL "4"
# Linux (in systemd override)
Environment="OLLAMA_NUM_PARALLEL=4"
```

Four concurrent inference slots per loaded model. Each slot uses additional RAM proportional to context length. Queue depth defaults to 512 via `OLLAMA_MAX_QUEUE`.

## Step 7: Firewall (Windows Reef Only)

```powershell
New-NetFirewallRule -DisplayName "Ollama LAN" -Direction Inbound -LocalPort 11434 -Protocol TCP -Action Allow
New-NetFirewallRule -DisplayName "Open WebUI LAN" -Direction Inbound -LocalPort 3000 -Protocol TCP -Action Allow
```

## Upgrading Open WebUI

Back up first. An upgrade converts the database, and an older version cannot sign anyone in against a converted one. Rolling back means restoring the backup and running the old version.

**Docker:**

```bash
docker stop open-webui
docker run --rm -v open-webui:/data -v "$PWD":/backup --entrypoint tar \
  ghcr.io/open-webui/open-webui:v0.14.3 czf /backup/open-webui-backup.tar.gz -C /data .
docker rm open-webui
```

Then run the `docker run` command from Step 4. Everyone may need to sign in again.

**Without Docker:**

Stop the server. Before you run `pip install open-webui==0.14.3`, copy the data folder and the `.webui_secret_key` file from the folder where you run `open-webui serve`. Unless you set `DATA_DIR`, the data folder is `open_webui/data` inside the environment's `site-packages`, so do not delete the environment before you copy it.

The backup holds chat history and secrets. Store it encrypted.

## What's Next

- [Connect client devices](fish-guide.md)
- [Set up users and permissions](multi-user.md)
- [Enable remote access](remote-access.md)
- [Review technology versions and the update plan](technology-update-plan.md)

---
*Part of [SHOAL: Shared Home/Office AI, Locally](../README.md)*
