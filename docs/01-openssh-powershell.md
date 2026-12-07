# Lab 1 — SSH Access (OpenSSH Server) & PowerShell Basics

## Goal

Administer `win-srv-01` directly from WSL over `ssh` with **PowerShell** as the default shell (lighter and more convenient than RDP, and aligned with real-world Windows Server Core administration).

---

## Key Concepts

- **Windows Capabilities**: optional features installed online (`Get-WindowsCapability`, `Add-WindowsCapability`).
- **PowerShell Pipeline (`|`)**: unlike Linux pipes (which pass text), PowerShell passes **objects** that can be filtered with `Where-Object` or projected with `Select-Object`.
- **Windows Services**: registering, starting, and configuring services (`New-Service`, `Start-Service`, `Set-Service`, `Get-Service`).
- **Windows Firewall**: inspecting and managing network rules (`Get-NetFirewallRule`, `New-NetFirewallRule`).
- **Windows Registry in PowerShell**: registry hives such as `HKLM:\` are navigated and modified like filesystem paths (`New-ItemProperty`).

---

## Steps Performed

### 1. Save a clean snapshot

Before making changes to the VM:

```bash
vagrant snapshot save clean-state
```

> Lets you roll back to a clean state at any time with `vagrant snapshot restore clean-state`.

### 2. Check and install OpenSSH Server (PowerShell Admin)

```powershell
# Check OpenSSH capability status
Get-WindowsCapability -Online | Where-Object Name -like 'OpenSSH*'

# Install OpenSSH Server
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
```

### 3. Troubleshooting: `sshd` service not found

Even with `OpenSSH.Server` showing `State : Installed` (and after `Restart-Computer`), `Start-Service sshd` failed with `Cannot find any service with service name 'sshd'`.

**Diagnosis:**

```powershell
Get-Service *ssh*
Get-ChildItem C:\Windows\System32\OpenSSH
```

- `sshd.exe` was present on disk, but the Windows service had not been registered (common on pre-built/Sysprep images).

**Fix — register and start the service manually:**

```powershell
New-Service -Name sshd -DisplayName "OpenSSH SSH Server" -BinaryPathName "C:\Windows\System32\OpenSSH\sshd.exe" -StartupType Automatic
Start-Service sshd
Get-Service sshd
```

### 4. Verify the Windows Firewall rule (port 22)

```powershell
Get-NetFirewallRule -Name *ssh* | Select-Object Name, DisplayName, Enabled, Action
```

Expected output: `OpenSSH-Server-In-TCP` with `Enabled : True` and `Action : Allow`.

### 5. Set PowerShell as the default SSH shell

By default, OpenSSH on Windows spawns `cmd.exe`. Update the registry key to launch PowerShell instead:

```powershell
New-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH" -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```

### 6. SSH shortcut on WSL

In `~/.ssh/config` (with `chmod 600 ~/.ssh/config`):

```sshconfig
Host win-srv
    HostName <VM_IP>
    User vagrant
```

Quick connection from any directory in WSL:

```bash
ssh win-srv
```

---

## Automation

All Windows-side steps (capability installation, `sshd` service registration, firewall rule, PowerShell default shell) are automated in the `config.vm.provision "shell"` block of [`Vagrantfile`](../Vagrantfile), so any fresh `vagrant up` is SSH-ready out of the box.
