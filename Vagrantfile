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

  # Example PowerShell provisioning (uncomment to run commands on boot)
  # config.vm.provision "shell", inline: <<-POWERSHELL
  #   Write-Host "Windows Server ready: $(hostname)"
  # POWERSHELL
end
