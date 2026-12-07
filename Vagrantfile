# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  # Windows Server 2022 (Desktop Experience, WinRM + RDP enabled, VirtIO drivers)
  config.vm.box = "jborean93/WindowsServer2022"
  config.vm.hostname = "win-srv-01"

  # WinRM communication (default box credentials)
  config.vm.communicator = "winrm"
  config.winrm.username = "vagrant"
  config.winrm.password = "vagrant"

  # Disable default synced folder (9p/NFS is not supported on Windows guests)
  config.vm.synced_folder ".", "/vagrant", disabled: true

  config.vm.provider :libvirt do |v|
    v.cpus = 4
    v.memory = 4096
    v.graphics_type = "spice"
    v.video_type = "qxl"
  end

  # Provision OpenSSH Server with PowerShell as the default shell
  config.vm.provision "shell", inline: <<-'POWERSHELL'
    $ErrorActionPreference = "Stop"

    $cap = Get-WindowsCapability -Online | Where-Object Name -like 'OpenSSH.Server*'
    if ($cap.State -ne 'Installed') {
      Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
    }

    if (-not (Get-Service -Name sshd -ErrorAction SilentlyContinue)) {
      New-Service -Name sshd -DisplayName "OpenSSH SSH Server" -BinaryPathName "C:\Windows\System32\OpenSSH\sshd.exe" -StartupType Automatic
    }

    Set-Service -Name sshd -StartupType Automatic
    Start-Service sshd

    if (-not (Get-NetFirewallRule -Name "OpenSSH-Server-In-TCP" -ErrorAction SilentlyContinue)) {
      New-NetFirewallRule -Name "OpenSSH-Server-In-TCP" -DisplayName "OpenSSH SSH Server (sshd)" -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22
    }

    New-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH" -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force | Out-Null
  POWERSHELL
end
