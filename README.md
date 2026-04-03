[← Back to Profile](https://github.com/vlonfat)

# MSL — Pseudo Mac Subsystem Linux

## Concept

The goal of this project is to provide a lightweight Linux environment for Mac, inspired by WSL2 on Windows: an Ubuntu container running in Docker with mounted folders.

The container itself is disposable and only provides the base Linux environment 
(gcc, python3, git, SDKMAN, pyenv...). Installed language versions, virtual 
environments, and project files are stored on your Mac through mounted volumes 
and survive container rebuilds.

System tools are reinstalled on each rebuild. Only what lives in the mounted 
volumes is persisted.


```
Mac
└── Docker (Rancher Desktop)
    └── Ubuntu 24.04 (dev-master)
        ├── ~/workdir            ←→  ~/Desktop/msl/workdir
        ├── ~/venvs              ←→  ~/Desktop/msl/environnements/venvs
        ├── ~/.pyenv/versions    ←→  ~/Desktop/msl/environnements/pyenv-versions
        ├── ~/.sdkman/candidates ←→  ~/Desktop/msl/environnements/sdkman
        ├── ~/.gitconfig         ←→  ~/.gitconfig (Mac)
        └── ~/.ssh               ←→  ~/.ssh (Mac)
```

---

## Installation (once)

### 1. Clone project
```bash
git clone <repo-url> 
```

### 2. Install

Two options :

#### Option A — Automated (Ansible)

```bash
# Install Ansible if needed
brew install ansible

# Step 1 : install Rancher Desktop
ansible-playbook ~/Desktop/msl/ansible/setup-rancher.yml
```

Then configure Rancher Desktop manually :
```
Settings → Kubernetes       : disabled
Settings → Container Engine : dockerd
Settings → Configure PATH   : yes
→ Restart Rancher Desktop
```

```bash
# Step 2 : setup MSL (build image, create folders, add aliases, configure SSH)
ansible-playbook ~/Desktop/msl/ansible/setup-msl.yml

source ~/.zshrc
mslssh
```

#### Option B — Manual

**Install Rancher Desktop**
```
https://rancherdesktop.io
Settings → Kubernetes       : disabled
Settings → Container Engine : dockerd
Settings → Configure PATH   : yes
```

**Add aliases to `~/.zshrc`**
```bash
# MSL - Mac Subsystem Linux
alias mslstart='docker start dev-master && until ssh -o StrictHostKeyChecking=no dev@localhost -p 2222 2>/dev/null; do sleep 0.5; done'
alias mslstop='docker stop dev-master'
alias mslssh='ssh dev@localhost -p 2222'
alias mslrm='docker stop dev-master ; docker rm dev-master'
alias mslbuild='docker build -t linux-master ~/Desktop/msl/docker/'
alias mslrebuild='docker stop dev-master ; docker rm dev-master ; docker rmi linux-master ; docker build -t linux-master ~/Desktop/msl/docker/'
alias mslrun='docker run -d -p 2222:22 \
  -v ~/Desktop/msl/workdir:/home/dev/workdir \
  -v ~/Desktop/msl/environnements/venvs:/home/dev/venvs \
  -v ~/Desktop/msl/environnements/pyenv-versions:/home/dev/.pyenv/versions \
  -v ~/Desktop/msl/environnements/sdkman:/home/dev/.sdkman/candidates \
  -v ~/.gitconfig:/home/dev/.gitconfig \
  -v ~/.ssh:/home/dev/.ssh \
  --name dev-master linux-master'
alias mslsshfix='ssh-keygen -R "[localhost]:2222" && ssh-copy-id -p 2222 dev@localhost'
```

```bash
source ~/.zshrc
```

**Build and launch**
```bash
mslbuild
mslrun
mslsshfix
mslssh
```

**VS Code Remote-SSH setup**

In `~/.ssh/config` :
```
Host msl
  HostName localhost
  Port 2222
  User dev
```

VS Code → install **Remote - SSH** extension then `Cmd+Shift+P` → `Remote-SSH: Connect to Host` → `msl`

---

## Default tools

| Tool | Version | Usage |
|---|---|---|
| Ubuntu | 24.04 LTS | Base OS |
| gcc / g++ | 13.3.0 | C/C++ compilation |
| gdb | — | Debugger |
| make / cmake | — | Build systems |
| python3 | 3.12.3 | Python |
| pip / venv | — | Python packages and environments |
| php | 8.3.6 | PHP |
| vim / nano | — | Terminal editors |
| git | 2.43.0 | Version control |
| curl / wget | — | Downloads |
| nmap / netcat | — | Network tools |
| unzip / zip | — | Compression |
| pyenv | 2.6.26 | Python version manager |
| SDKMAN | 5.22.4 | Java, Node, Scala version manager |

---

## Commands

**`mslstart`** — Starts the container and connects via SSH automatically. Use at the beginning of each session.

**`mslstop`** — Stops the container cleanly. Zero resource consumption, all files preserved. Use at the end of each session.

**`mslssh`** — Connects via SSH if the container is already running. Useful to open a second terminal.

**`mslbuild`** — Builds the image without touching the container. Use after modifying the Dockerfile if no container exists.

**`mslrun`** — Creates and launches the container with all mounted volumes. Use only after a rebuild.

**`mslrm`** — Deletes the container without deleting the image. Files are intact. Relaunch with `mslrun` after.

**`mslrebuild`** — Full rebuild when you modify the Dockerfile. Relaunch with `mslrun` after.

**`mslsshfix`** — Removes the old SSH key and copies the new one. Run after every rebuild. (password = dev)

---

## Workflows

**Daily**
```bash
mslstart    # beginning of session
mslstop     # end of session
```

**After modifying the Dockerfile**
```bash
mslrebuild
mslrun
mslsshfix # to avoid password
mslssh
```

**New Python project**
```bash
cd ~/workdir
git clone https://github.com/.../project
cd project
python3 -m venv venv
source venv/bin/activate
pip install what-you-need
```

**Install a Java/Node/Scala version**
```bash
sdk install java
sdk install node
sdk install kotlin
```

**Switch version**
```bash
sdk use xxx       # switch version
```

**Install a Python version**
```bash
pyenv install 3.11.0
pyenv local 3.11.0   # use for this project
```

**Remove python version**
```bash
pyenv uninstall x.x.x
```
---

## Known limitations

- `sdk uninstall <candidate>` does not work as expected because SDKMAN is installed 
  in `/opt/sdkman` while candidates are stored in the mounted volume `~/.sdkman/candidates`.
  Use `rm -rf` instead:
```bash
  # Instead of: sdk uninstall kotlin 2.3.20
  rm -rf ~/.sdkman/candidates/kotlin
```

## Data persistence

The container is **disposable**, everything that matters lives on your Mac in `~/Desktop/msl/`.

```
sdk install java        →  saved in environnements/sdkman ✅
pyenv install 3.11      →  saved in environnements/pyenv-versions ✅
python3 -m venv venv    →  saved in workdir or venvs ✅
git config              →  directly from your Mac ✅
SSH keys                →  directly from your Mac ✅
```

Even after `mslrebuild` or `mslrm` :
```
System tools (gcc, php...)  →  recreated at rebuild
Your environments           →  intact on your Mac ✅
```

---

## File structure

| Mac folder | Linux folder | Content |
|---|---|---|
| `~/Desktop/msl/workdir` | `~/workdir` | Projects and assignments |
| `environnements/venvs` | `~/venvs` | Shared Python venvs |
| `environnements/pyenv-versions` | `~/.pyenv/versions` | Python versions |
| `environnements/sdkman` | `~/.sdkman/candidates` | Java, Node, Scala... |
| `~/.gitconfig` | `~/.gitconfig` | Git config |
| `~/.ssh` | `~/.ssh` | SSH keys and config |

---

## Important notes
- Password = dev
- Python venvs → always create them from Linux (Linux binaries)
- After a rebuild → always run `mslsshfix`
- `git push/pull` → automatically uses your Mac SSH keys
- VS Code Remote-SSH → connect to `msl` from the extension
