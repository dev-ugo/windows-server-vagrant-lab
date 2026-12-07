# Windows Server 2022 Lab (Vagrant + libvirt / WSL2)

A simple lab setup to spin up and experiment with a **Windows Server 2022 (Desktop Experience)** VM directly from WSL2 (or Linux) using **Vagrant** and **KVM/libvirt**.

---

## Prerequisites

- **WSL2** (Ubuntu/Debian) with:
  - `systemd=true` enabled in `/etc/wsl.conf`
  - Nested virtualization enabled (`/dev/kvm` available — if needed, add `nestedVirtualization=true` under `[wsl2]` in `C:\Users\<you>\.wslconfig`)
  - At least **8 GB of RAM** allocated to WSL2 (the VM uses 4 GB by default)

### Installation (Ubuntu / Debian)

```bash
# 1. QEMU / libvirt + RDP client (for GUI access via WSLg)
sudo apt update
sudo apt install -y qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils freerdp2-x11

# 2. Vagrant (official HashiCorp repository)
wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install -y vagrant

# 3. vagrant-libvirt plugin
sudo apt install -y build-essential libxslt-dev libxml2-dev libvirt-dev zlib1g-dev ruby-dev
vagrant plugin install vagrant-libvirt

# 4. KVM/libvirt permissions & service startup
sudo usermod -aG kvm,libvirt "$USER"
sudo systemctl enable --now libvirtd

# 5. Set libvirt as the default provider (avoids VirtualBox errors on WSL)
echo 'export VAGRANT_DEFAULT_PROVIDER=libvirt' >> ~/.bashrc
export VAGRANT_DEFAULT_PROVIDER=libvirt
```

> Open a new WSL terminal after `usermod` so the `kvm` and `libvirt` groups take effect (if using `zsh`, replace `~/.bashrc` with `~/.zshrc`).

---

## Quick Start

```bash
vagrant up --provider=libvirt
```

> The first run downloads the `jborean93/WindowsServer2022` box (several GB), which may take a few minutes.

**Default credentials:**
- Username: `vagrant`
- Password: `vagrant`

---

## Connecting to the VM

### 1. Get the VM IP address

```bash
vagrant winrm-config | grep HostName
```

### 2. SSH (PowerShell — recommended for CLI)

OpenSSH Server is automatically provisioned on first boot with PowerShell as the default shell:

```bash
ssh vagrant@<VM_IP>
```

### 3. RDP (Graphical session)

- **From WSL (via WSLg):**
  ```bash
  xfreerdp /v:<VM_IP> /u:vagrant /p:vagrant /cert:ignore /dynamic-resolution +clipboard
  ```
- **From Windows** (if port `3389` is not already in use on the Windows host):
  Open **Remote Desktop Connection** (`mstsc.exe`) and connect to `127.0.0.1:3389`.

---

## Useful Commands

### VM Lifecycle

| Action | Command |
| --- | --- |
| Check VM status | `vagrant status` |
| Start the VM | `vagrant up` |
| Stop the VM | `vagrant halt` |
| Restart (and apply `Vagrantfile` changes) | `vagrant reload` |
| Completely delete the VM | `vagrant destroy -f` |

### Snapshots (recommended before experimenting)

```bash
# Save a clean state
vagrant snapshot save clean-state

# List snapshots
vagrant snapshot list

# Restore a snapshot
vagrant snapshot restore clean-state

# Delete a snapshot
vagrant snapshot delete clean-state
```

---

## Customization

Everything is configured in [`Vagrantfile`](./Vagrantfile):
- **CPU / RAM**: adjust `v.cpus` and `v.memory`.
- **Automated scripts**: edit or add `config.vm.provision "shell"` blocks to run PowerShell scripts on boot (OpenSSH Server is provisioned by default).

---

## Lab Notes

Step-by-step notes, commands, and troubleshooting from each practice lab:
- [01 — OpenSSH Server & PowerShell basics](./docs/01-openssh-powershell.md)
