# Prepare your laptop for the tutorial

Dated 2026-12-02 · R4 + UMRS tutorial · EN ([日本語](../ja/00-prework.md))

Complete sections 1–5 **before the event**. You will prepare a minimal local
R4 + UMRS stack, multilingual embeddings for Lab 1.4, a working console, and
the lab packages. Allow **30–60 minutes**, mostly downloads; the event-day
check takes 5 minutes. If anything fails,
[get help before the event](#troubleshoot-setup-failures).

## 1. Check your laptop

| Item | Supported (tested) | Best effort (not yet tested) | Not supported |
|---|---|---|---|
| Operating system (OS) | Linux x86_64 | macOS (Apple silicon or Intel), Windows 11 with WSL2 | Windows without WSL2 |
| Memory (RAM) | 16 GB or more | — | Under 16 GB |
| Disk | 15 GB full or 10 GB minimal, **plus** the chat model below, **1.13 GB** multilingual embedder, and **5 GB for labs**. For local image builds, allow 30 GB plus models instead. | — | Less |
| Graphics processing unit (GPU) | Not needed | An NVIDIA GPU speeds up the model | — |

macOS is best effort until the one-command path runs live on a fresh Mac. We
expect it to work; please try it and report the result.

You also need:

- `git`, `python3`, `curl`, `nc`, `openssl`, and `uv`
- Free ports 8080 and 5555–5563
- **One** engine: Docker with Compose v2, or Podman 4.7+ (`podman compose`)
  with Docker Compose v2 as provider. Python `podman-compose` is unsupported.
- Provider installation: macOS uses `brew install podman docker-compose`;
  Linux uses `docker-compose-plugin` or the Compose v2 binary.

### Install the host tools

First check what is already installed:

```bash
git --version
python3 --version
curl --version
nc -h
openssl version
uv --version
```

If a command is missing, follow the instructions for your system.

**Debian or Ubuntu Linux, and Ubuntu in Windows 11 WSL2:**

```bash
sudo apt-get update
sudo apt-get install -y git python3 curl netcat-openbsd openssl
```

`netcat-openbsd` provides the `nc` command. On Windows, run these commands
inside Ubuntu, not PowerShell.

**Fedora, Rocky Linux, or AlmaLinux:**

```bash
sudo dnf install -y git python3 curl nmap-ncat openssl
```

`nmap-ncat` provides the `nc` command.

**macOS:** Install Apple's Command Line Tools and use Homebrew for Git and
Python. macOS already includes `curl`, `nc`, and LibreSSL's `openssl`.

```bash
xcode-select --install
eval "$(brew shellenv)"
brew install git python
hash -r
```

On macOS, Linux, and Ubuntu in WSL2, install **uv** with Astral's official
standalone installer:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

When the installer finishes, open a new terminal and check `uv --version`. If
the shell cannot find `uv`, follow the PATH instructions printed by the
installer. After installation, rerun the six version checks above. Then
continue with the container-engine setup in section 1A.

### Estimate your model download

The stack selects a free model for your memory; add its size to the disk space.

| Your machine | Model | Download |
|---|---|---|
| 16 GB to under 48 GB RAM without a ≥ 12 GB GPU (and Apple silicon without the Ollama app) | `qwen2.5:7b` | 4.7 GB |
| Under 48 GB RAM with a ≥ 12 GB NVIDIA GPU, or Apple silicon with 24 GB to under 48 GB RAM **with the [Ollama app](https://ollama.com/download) installed** | `qwen2.5:14b` | 9.0 GB |
| 48 GB RAM or more | `qwen3:30b` | 18.6 GB |
| Only when requested ([command](#use-the-smallest-model-when-requested)) | `llama3.2:3b` | 2.0 GB |

For a slow network, add `--model qwen2.5:7b` to either full command in
section 3. The model works on a laptop's central processing unit (CPU), but
answers can take tens of seconds.

**Container VM memory is different from total laptop RAM.** Start the Docker
Desktop or Podman VM at **8 GB** for this tutorial's lightweight combination:
`STANDALONE_MINIMAL=1` plus native Ollama on macOS
(`STANDALONE_MODEL_HOST=native`). Use **16 GB** for the full image
(`STANDALONE_MINIMAL=0`) or when Ollama also runs inside the VM. Larger models
need the additional host/model memory shown above. This does not lower the
16 GB total-laptop requirement or change the shared-memory checks on Linux/WSL2.

## 1A. Install and verify a container engine

**Simplest path:** on apt/dnf/pacman-based Linux or macOS with Homebrew, let
`./r4-local up` handle it. Before checking the engine, it presents one plan for
any missing host tools, Docker/Podman + Compose v2, uv, and native Ollama on
macOS. An interactive yes (or `--yes`) authorizes those downloads and starts;
the package manager may request sudo. **Nothing downloads without your
approval**, no vendor repository or shell startup file is added, and current
engines are left alone. An explicit `STANDALONE_MODEL_HOST=container` prevents
a native-Ollama install. Declining stops without changing the host, so use the
manual steps below in that case or on an unsupported OS/package manager.

1. If an engine is installed, run its checks:

   ```bash
   # Docker
   docker compose version && docker info

   # Podman
   podman compose version && podman info
   ```

2. If either passes, go to section 2. Otherwise, approve `up`'s plan or install
   **one** engine manually using your OS path below.

### Linux: install rootless Podman

Docker Desktop is not needed. For Debian or Ubuntu:

```bash
sudo apt-get update
sudo apt-get install -y podman docker-compose-v2 uidmap dbus-user-session
sudo loginctl enable-linger "$USER"
systemctl --user enable --now podman.socket
```

For Fedora, Rocky Linux, or AlmaLinux:

```bash
sudo dnf install -y podman docker-compose
sudo loginctl enable-linger "$USER"
systemctl --user enable --now podman.socket
```

Verify Compose and the rootless service:

```bash
podman --version
podman compose version
podman info
```

Keep an already working Docker installation and select its command in section
3.

### macOS: install Podman with Homebrew

1. Install Podman and Compose v2:

   ```bash
   eval "$(brew shellenv)"
   brew install podman docker-compose
   hash -r
   ```

2. The **8 GB allocation below is the default only for minimal services plus
   native [Ollama](https://ollama.com/download)**. On a 16 GB Mac, use the
   native app. For the full image or chat inside the container, use 16 GB if
   the Mac has enough total and available memory; replace `--memory 8192` with
   `--memory 16384`. Skip `podman machine init` if a machine exists.

   ```bash
   podman machine init --memory 8192 --disk-size 30
   podman machine start
   ```

3. Verify the engine; `podman compose` uses Homebrew's Compose v2 plugin.

   ```bash
   podman compose version
   podman info
   ```

4. For the lightweight 8 GB VM path, install and open native Ollama, then
   add `STANDALONE_MODEL_HOST=native` to `up` in section 3. The app uses Mac
   memory outside the VM and Metal rather than CPU emulation inside it.

   ```bash
   brew install --cask ollama
   open -a Ollama
   ```

5. To resize an existing VM without deleting its volumes, stop the stack and
   choose the memory for the profile you will actually run:

   ```bash
   ./r4-local down
   podman machine stop
   podman machine set --memory 16384  # use 8192 only for minimal + native Ollama
   podman machine start
   ```

   Docker Desktop users make the same choice under **Settings → Resources →
   Memory**: 8 GB only for minimal + native Ollama, or 16 GB for
   full/model-in-container.

### Windows 11: set up WSL2 and an engine

Native Windows is unsupported. Run all R4 commands inside an Ubuntu Windows
Subsystem for Linux 2 (WSL2) distribution. Choose one engine path.

#### Choice A: use Docker Desktop WSL integration

1. Install Docker Desktop for Windows and enable WSL integration for Ubuntu.
2. Verify Docker in Ubuntu:

   ```bash
   docker compose version
   docker info
   ```

3. Use the Docker command in section 3.

#### Choice B: use rootless Podman in Ubuntu

1. If needed, install Ubuntu from Windows PowerShell:

   ```powershell
   wsl --install -d Ubuntu
   ```

2. In Ubuntu, install Podman and enable systemd:

   ```bash
   sudo apt-get update
   sudo apt-get install -y podman docker-compose-v2 uidmap dbus-user-session
   printf '[boot]\nsystemd=true\n' | sudo tee /etc/wsl.conf
   ```

3. Save your WSL work. This closes open sessions but keeps files and volumes.
   Restart WSL from Windows PowerShell:

   ```powershell
   wsl --shutdown
   ```

4. Reopen Ubuntu and enable the rootless service:

   ```bash
   sudo loginctl enable-linger "$USER"
   systemctl --user enable --now podman.socket
   ```

5. Verify Podman:

   ```bash
   podman --version
   podman compose version
   podman info
   ```

## 2. Get R4 and the tutorial material

The guide repository and R4 runtime checkout are separate. The guide cannot
start the stack; clone R4 for the runtime and `docs/tutorial/` lab material.

1. Clone with the submodule:

   ```bash
   git clone --recurse-submodules https://github.com/R-CCS-HPBD/r4.git
   ```

2. Enter the checkout:

   ```bash
   cd r4
   ```

3. If you omitted `--recurse-submodules`, initialize UMRS:

   ```bash
   git submodule update --init umrs
   ```

Run all remaining commands from this `r4` directory, not the guide repository.

## 3. Start the local multilingual stack

1. Install [Bun](https://bun.sh) 1.3.14+ for R4's terminal user interface
   (TUI); `up` installs its dependencies only when Bun is already present.

   ```bash
   curl -fsSL https://bun.sh/install | bash
   ```

2. Open a new terminal and check Bun:

   ```bash
   bun --version
   ```

3. From the R4 checkout, run **one** full command for your verified engine.

   **Docker:**

   ```bash
   STANDALONE_ENGINE=docker STANDALONE_MULTILINGUAL=1 STANDALONE_MINIMAL=1 ./r4-local up
   ```

   **Podman:**

   ```bash
   STANDALONE_ENGINE=podman STANDALONE_MULTILINGUAL=1 STANDALONE_MINIMAL=1 ./r4-local up
   ```

The inline choices need no `export`. Reuse the full command on every restart to
retain the minimal package and multilingual embedder. See the optional
[startup-option reference](#review-the-startup-options) for details.

Startup checks memory, disk, ports, and tools; downloads the model; starts local
UMRS (database, object store, model server) in containers; installs the `r4`
client in `.venv/`; registers source `standalone`; and smoke-tests one chat,
document upload, and query. The client needs [`uv`](https://docs.astral.sh/uv/);
if missing, startup prints installation instructions. Append `--yes` to accept
all default answers. For Bun failure, see [troubleshooting](#troubleshoot-setup-failures).

## 4. Verify the stack and open the console

1. In the R4 checkout, check services:

   ```bash
   ./r4-local status
   ```

2. Only after `up` succeeds, run diagnostics:

   ```bash
   ./r4-local doctor
   ```

   Check the ✓ / ✗ lines. The `ollama parallel slots` hint
   (`OLLAMA_NUM_PARALLEL`, with an `env/local.env` recipe) and the
   `plane conformance` warning (`R4_RUN_E2E=1 pytest …`) are developer-only.
   They are not tutorial failures; no action is needed.

3. Open the console:

   ```bash
   source .venv/bin/activate
   r4
   ```

4. Select and check the local source:

   ```text
   /source                 # pick "standalone"
   /health                 # gateway, endpoints, platform check: all green?
   /models                 # the chat model that startup downloaded
   ```

   `/` starts a console command. `!` runs a workspace shell command and also
   shows its output to the model.

5. Type *Say hello in one sentence.* Expect a one-sentence answer; `/health`
   should be all green.

## 5. Install the lab packages and run the final check

The agent runs Python locally. Console `!` starts a login shell that might
select another Python, so use the client's `.venv/bin/python` exactly as shown.

1. Install the packages in the console:

   ```text
   !uv pip install --python .venv/bin/python matplotlib pandas numba
   ```

2. Verify the required imports, then check the optional Numba accelerator:

   ```text
   !.venv/bin/python -c "import numpy, matplotlib, pandas, pytest; print('labs ok')"
   !.venv/bin/python -c "import numba; print('numba ok')"
   ```

   The first command must print `labs ok`. `matplotlib` and `pandas` make plots.
   Numba accelerates one Lab 1.3 solver, but the NumPy route works without it.
   If only the optional Numba check fails, continue and tell us.

3. Enter `/quit`, then press **Ctrl+Q** within 3 seconds.

4. In the terminal, run the read-only final check:

   ```bash
   ./r4-local check --tutorial
   ```

   The table covers the stack, console, Bun, lab packages/files, Lab 1.3
   eikonal tests, International Seismological Centre (ISC) Bulletin access,
   free disk, and model context. `/context`
   shows a 32,768-token window and smaller 25,395 working budget; Lab 1.1
   explains the difference.

5. Confirm the results:

   - `/health` is all green and chat returned one sentence.
   - Required imports printed `labs ok`; only the optional Numba check may fail.
   - No row is `FAIL`; `WARN` rows are acceptable.

   Send us the whole table for any `FAIL`. Otherwise, you are ready.

6. Stop the stack until the event; your data stays local. To restart, reuse the
   full Docker or Podman command from section 3.

   ```bash
   ./r4-local down
   ```

7. **Do not uninstall before the tutorial.** Keep the stopped stack and its data.
   Only if we explicitly ask you to destroy a disposable test installation,
   including its service images, run this separately for each engine you used:

   ```bash
   STANDALONE_ENGINE=docker ./r4-local uninstall --yes
   STANDALONE_ENGINE=podman ./r4-local uninstall --yes
   ```

   Run only the command for the engine you actually used, never both just
   because both are installed. Each command destroys that engine's containers,
   projects, knowledge vectors, stored files, downloaded models, and service
   images, including optional profiles. It leaves the checkout,
   `env/.env.secrets`, `env/local.env`, and your r4 client configuration alone.
   To destroy only the data and keep cached images, use
   `deploy/standalone/standalone.sh reset --yes` instead.

## 6. Know where your data goes

Files and results use local SeaweedFS, document vectors use local Postgres +
pgvector, and the model uses local Ollama. Nothing goes to an external AI
service; the tutorial covers when and how to choose otherwise.

One lab intentionally goes online to download a real earthquake's observed
arrival times from the public ISC Bulletin (International Seismological Centre
(2026), On-line Bulletin, https://doi.org/10.31905/D808B830). Only that event
request leaves your laptop. Offline, the lab uses a synthetic event made from
computed mock observations; label its results as synthetic.

## Troubleshoot setup failures

- **`no supported container engine found`:** finish your OS setup in section 1A
  and rerun `up`. Never use `doctor` to test installation: after failed `up`,
  it only reports that gateway, UMRS, and retrieval-augmented generation (RAG)
  containers never started. Run it
  after `up` succeeds.
- **Bun will not install:** after section 3, run `.venv/bin/r4 tui install`
  from the R4 checkout for the release binary. The plain line interface is only
  a diagnostic fallback; the pane-based tutorial and final console check need
  Bun or this release binary.
- **A check fails:** send [support channel / e-mail — to be announced] the
  whole `./r4-local check --tutorial` table and `/health` (or `r4 doctor`)
  output before the event.

## Optional configuration and maintenance

### Review the startup options

- `STANDALONE_MINIMAL=1` keeps Markdown RAG, embeddings, ordinary PDF/PPTX text
  parsing, and chat, but omits Docling layout
  extraction and GLiNER pre-tagging. Otherwise, full is the default image.
- `STANDALONE_MULTILINGUAL=1` stages the measured **1.13 GB**
  `intfloat/multilingual-e5-base` model in separate **me5b** space for reliable
  Japanese retrieval, leaving the original e5 space and volumes intact.
  Otherwise, e5-base-v2 is the default embedder.

### Use the smallest model when requested

Only if we requested `llama3.2:3b` (2.0 GB), use this Docker command instead of
the standard section 3 command:

```bash
STANDALONE_ENGINE=docker STANDALONE_MULTILINGUAL=1 STANDALONE_MINIMAL=1 ./r4-local up --model llama3.2:3b
```

### Update the client and console

After installing Bun later than section 3, or after a later `git pull`, update
the client and console. Rerunning `up` leaves the existing client unchanged.

```bash
uv sync --all-packages --extra client --inexact && make tui-deps
```

### Check R4 without the console

With `.venv` activated, these are the fallback source, health, and chat checks:

```bash
r4 source use standalone
r4 doctor
r4 chat "…"
```
