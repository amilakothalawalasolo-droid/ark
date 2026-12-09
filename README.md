# Ark — Stateless Alpine Linux Terminal Workstation

**Ark** is a lightweight, portable, stateless containerized terminal workstation built on **Alpine Linux 3.25**. It gives SysAdmins, Network Engineers, Security Analysts, and DevOps Engineers a consistent, reproducible toolset anywhere Docker is installed—without cluttering the host operating system.

---

## 1. Architecture & Alpine Linux Base

Unlike Debian/Ubuntu containers (`glibc` + `apt`), **Ark** runs on **Alpine Linux** (`musl libc` + `apk`), resulting in minimal disk size and near-instant container startup.

* **Base OS:** `alpine:3.25`
* **User:** `dev` (UID `1000`, non-root) — matches standard host Linux user IDs to prevent file permission conflicts on mounted volumes.
* **Working Directory:** `/workspace` — maps directly to your active host project directory.
* **Temporary Package Installation (`apk`):** Because the container is stateless, any package installed inside a running session disappears on exit. To test a temporary package as root inside a running session:
  ```bash
  docker exec -u 0 -it <container_name_or_id> sh
  apk update && apk add --no-cache <package-name>
  ```

---

## 2. Installation & Setup Guide

### Prerequisites
* Docker Engine (or Docker Desktop) installed on Linux, macOS, or Windows (WSL2).
* Git installed to clone this repository.

### Step 1: Clone the Repository
```bash
git clone [https://github.com/amilakothalawalasolo-droid/ark.git](https://github.com/amilakothalawalasolo-droid/ark.git)
cd ark
```

### Step 2: Build the Docker Image
```bash
docker build -t my-stack/ark:latest ./ark
```

### Step 3: Configure Persistent History & Shell Alias
To keep your command history across ephemeral sessions and launch `ark` from any directory with a single word, add the following to your host `~/.bashrc` or `~/.zshrc`:

```bash
mkdir -p ~/.dev-state/history && touch ~/.dev-state/history/.bash_history

echo 'alias ark="docker run -it --rm -v \$(pwd):/workspace -v ~/.dev-state/history/.bash_history:/home/dev/.bash_history my-stack/ark:latest bash"' >> ~/.bashrc
source ~/.bashrc
```

### Step 4: Launch Ark
Navigate to any project folder and run:
```bash
ark
```
Type `exit` when finished. The container is automatically removed (`--rm`), leaving your host system completely clean.

---

## 3. Advanced Launch Modes

### Mount Host SSH, Git Config & GPG/Pass (Read-Only)
Use your existing SSH keys, Git identity, and encrypted passwords inside `ark` without copying secrets into the image:
```bash
docker run -it --rm \
  -v $(pwd):/workspace \
  -v ~/.dev-state/history/.bash_history:/home/dev/.bash_history \
  -v ~/.ssh:/home/dev/.ssh:ro \
  -v ~/.gitconfig:/home/dev/.gitconfig:ro \
  -v ~/.password-store:/home/dev/.password-store:ro \
  -v ~/.gnupg:/home/dev/.gnupg:ro \
  my-stack/ark:latest bash
```

### WireGuard VPN Sidecar Mode
Route all workstation network traffic through an isolated WireGuard tunnel by creating a `docker-compose.yml` alongside your `wg0.conf`:
```yaml
services:
  wireguard:
    image: lscr.io/linuxserver/wireguard:latest
    cap_add: [NET_ADMIN, SYS_MODULE]
    volumes:
      - ./wg0.conf:/config/wg_confs/wg0.conf:ro
    sysctls:
      - net.ipv4.conf.all.src_valid_mark=1

  dev:
    image: my-stack/ark:latest
    network_mode: "service:wireguard"
    depends_on: [wireguard]
    tty: true
    stdin_open: true
    volumes:
      - .:/workspace
      - ~/.dev-state/history/.bash_history:/home/dev/.bash_history
    command: bash
```
Start with:
```bash
docker compose run --rm dev
```

---

## 4. Included Tools & Individual Usage Guide

### A. Editor & Terminal Multiplexing

#### 1. `neovim` (`nvim`) — Modal Code & Text Editor
* Open a file: `nvim config.yaml`
* Open built-in file explorer: Press `Esc`, type `:Ex`, press `Enter`
* Fuzzy-find and open a file: `nvim $(fzf)`
* Save and quit: Press `Esc`, type `:wq`, press `Enter`

#### 2. `tmux` — Terminal Multiplexer
* Start a new session: `tmux`
* Split pane vertically: `Ctrl+b` then `%`
* Split pane horizontally: `Ctrl+b` then `"`
* Switch between panes: `Ctrl+b` then `Arrow Keys`
* Detach session (leave running): `Ctrl+b` then `d`

---

### B. Fast File Navigation, Search & Viewing

#### 3. `eza` — Modern `ls` Replacement
* Detailed file list: `eza -la`
* Directory tree (2 levels deep): `eza --tree --level=2`

#### 4. `fd` — Fast `find` Replacement
* Find all YAML files: `fd .yaml`
* Find hidden config files: `fd -H config`

#### 5. `ripgrep` (`rg`) — Fast Recursive Text Search (`grep` Replacement)
* Search for a string across all files: `rg "API_KEY"`
* Search only inside YAML files: `rg -t yaml "image:"`

#### 6. `fzf` — Interactive Fuzzy Finder
* Search command history: Press `Ctrl+r`
* Filter output interactively: `cat server.log | fzf`

#### 7. `bat` — Syntax-Highlighted File Viewer (`cat` Replacement)
* View file with line numbers and syntax colors: `bat Dockerfile`

#### 8. `zoxide` (`z`) — Smart Directory Jumper (`cd` Replacement)
* Initialize in session: `eval "$(zoxide init bash)"`
* Jump to a previously visited directory by partial name: `z ark`

#### 9. `tree` — Directory Structure Visualizer
* View 3 levels including hidden files: `tree -L 3 -a`

---

### C. Version Control & Structured Data (`JSON` / `YAML`)

#### 10. `git` — Distributed Version Control
* Check status & compact history: `git status` / `git log --oneline --graph`

#### 11. `lazygit` — Terminal UI for Git
* Launch interactive Git interface: `lazygit`
  * Stage/unstage file: `Space`
  * Commit changes: `c`
  * Push to remote: `P`
  * Quit: `q`

#### 12. `delta` — Syntax-Highlighted Git Diff Viewer
* View formatted diff: `git diff | delta`

#### 13. `jq` — Command-Line JSON Processor
* Pretty-print JSON: `cat response.json | jq '.'`
* Extract specific fields: `cat users.json | jq '.items[].email'`

#### 14. `yq` — Command-Line YAML Processor
* Read a YAML value: `yq '.services.dev.image' docker-compose.yml`
* Update a YAML value in-place: `yq -i '.services.dev.tty = false' docker-compose.yml`

---

### D. Security, Secrets & Remote Access

#### 15. `pass` — Standard Unix Password Manager
* List stored password entries: `pass ls`
* Decrypt and print a secret: `pass show cloud/production-db`

#### 16. `gnupg` (`gpg`) & `pinentry` — Encryption & Terminal Passphrase Prompt
* Bind terminal TTY before unlocking GPG keys: `export GPG_TTY=$(tty)`
* List secret keys: `gpg --list-secret-keys`

#### 17. `openssh-client` (`ssh`, `scp`) — Remote Server Access
* Connect via SSH key: `ssh -i ~/.ssh/id_ed25519 user@203.0.113.10`
* Copy files to remote host: `scp backup.tar.gz user@203.0.113.10:/tmp/`

#### 18. `wireguard-tools` (`wg`) — WireGuard Key Management & Diagnostics
* Generate private and public keypair: `wg genkey | tee privatekey | wg pubkey > publickey`
* Inspect active tunnel status: `wg show`

---

### E. Network Diagnostics & Packet Analysis

#### 19. `iproute2` (`ip`) — Network Interfaces & Routing Tables
* Brief interface & IP summary: `ip -br a`
* View routing table: `ip route`

#### 20. `iputils` (`ping`) — ICMP Connectivity Check
* Send 4 test packets: `ping -c 4 1.1.1.1`

#### 21. `mtr` — Real-Time Traceroute & Packet Loss Report
* Run non-interactive path report: `mtr -rw 8.8.8.8`

#### 22. `bind-tools` (`dig`) — DNS Lookup & Record Verification
* Query A record: `dig +short example.com A`
* Query specific DNS resolver: `dig @1.1.1.1 example.com MX`

#### 23. `nmap` — Network & Service Port Scanner
* Scan common ports and detect service versions: `nmap -sV -p 22,80,443 203.0.113.10`

#### 24. `netcat-openbsd` (`nc`) — TCP/UDP Port Reachability Test
* Check if TCP port 443 is open: `nc -zv 203.0.113.10 443`

#### 25. `tcpdump` — Live Packet Capture
* Capture DNS traffic on `eth0`: `tcpdump -i eth0 -n port 53`

---

### F. System Monitoring, Disk & File Transfer

#### 26. `htop` & `btop` — Interactive Process & System Monitors
* Classic process viewer: `htop`
* Modern resource dashboard (CPU, RAM, disk, network): `btop`

#### 27. `ncdu` — Interactive Disk Usage Analyzer
* Scan current workspace disk usage: `ncdu /workspace`

#### 28. `rsync`, `curl`, `wget`, `tar`, `gzip`, `xz`, `unzip` — File Sync, HTTP & Archives
* Incremental directory sync over SSH: `rsync -avz --progress ./dist/ user@host:/var/www/app/`
* Inspect HTTP response headers: `curl -I https://example.com`
* Download a file: `wget https://example.com/archive.tar.gz`
* Create & extract archives: `tar -czvf backup.tar.gz ./project` / `tar -xvf archive.tar.xz` / `unzip bundle.zip`

---

## 5. Maintaining & Updating Ark

1. **Add or Remove Packages:** Edit `ark/Dockerfile` and modify the package list under `RUN apk add --no-cache`.
2. **Rebuild the Image:**
   ```bash
   docker build -t my-stack/ark:latest ./ark
   ```
