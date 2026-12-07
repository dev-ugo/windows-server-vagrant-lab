# Lab 1 — Accès SSH (OpenSSH Server) & bases PowerShell

## Objectif

Pouvoir administrer `win-srv-01` directement en ligne de commande depuis WSL via `ssh`, avec **PowerShell** comme shell par défaut (plus léger et pratique que RDP, et proche des pratiques d'administration Windows Server Core en production).

---

## Concepts clés découverts

- **Windows Capabilities** : fonctionnalités optionnelles installées en ligne (`Get-WindowsCapability`, `Add-WindowsCapability`).
- **Pipeline PowerShell (`|`)** : contrairement à Linux qui transmet du texte, PowerShell transmet des **objets** que l'on filtre avec `Where-Object` ou `Select-Object`.
- **Services Windows** : enregistrer, démarrer et configurer un service (`New-Service`, `Start-Service`, `Set-Service`, `Get-Service`).
- **Pare-feu Windows** : inspecter et gérer les règles réseau (`Get-NetFirewallRule`, `New-NetFirewallRule`).
- **Registre Windows en PowerShell** : les ruches comme `HKLM:\` se manipulent comme des dossiers (`New-ItemProperty`).

---

## Étapes réalisées

### 1. Sauvegarde de sécurité (snapshot)

Avant toute modification sur la VM :

```bash
vagrant snapshot save clean-state
```

> Permet de revenir à un état propre à tout moment avec `vagrant snapshot restore clean-state`.

### 2. Vérifier et installer OpenSSH Server (en PowerShell Admin)

```powershell
# Vérifier l'état des fonctionnalités OpenSSH
Get-WindowsCapability -Online | Where-Object Name -like 'OpenSSH*'

# Installer OpenSSH Server
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
```

### 3. Diagnostic rencontré : service `sshd` introuvable

Même avec `OpenSSH.Server` en état `Installed` (et après `Restart-Computer`), `Start-Service sshd` renvoyait `Cannot find any service with service name 'sshd'`.

**Diagnostic :**

```powershell
Get-Service *ssh*
Get-ChildItem C:\Windows\System32\OpenSSH
```

- `sshd.exe` était bien présent sur le disque, mais le service Windows n'était pas enregistré (comportement fréquent sur les images pré-construites/Sysprep).

**Résolution — enregistrer le service manuellement :**

```powershell
New-Service -Name sshd -DisplayName "OpenSSH SSH Server" -BinaryPathName "C:\Windows\System32\OpenSSH\sshd.exe" -StartupType Automatic
Start-Service sshd
Get-Service sshd
```

### 4. Vérifier le pare-feu Windows (port 22)

```powershell
Get-NetFirewallRule -Name *ssh* | Select-Object Name, DisplayName, Enabled, Action
```

Résultat attendu : `OpenSSH-Server-In-TCP` avec `Enabled : True` et `Action : Allow`.

### 5. Définir PowerShell comme shell SSH par défaut

Par défaut, OpenSSH sur Windows ouvre `cmd.exe`. On change cette clé de registre pour obtenir directement PowerShell :

```powershell
New-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH" -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```

### 6. Raccourci SSH côté WSL

Dans `~/.ssh/config` (avec `chmod 600 ~/.ssh/config`) :

```sshconfig
Host win-srv
    HostName <VM_IP>
    User vagrant
```

Connexion rapide depuis n'importe quel dossier WSL :

```bash
ssh win-srv
```

---

## Automatisation

Toutes les étapes côté Windows (installation, création du service `sshd`, règle pare-feu, shell PowerShell par défaut) ont été intégrées dans le bloc `config.vm.provision "shell"` du [`Vagrantfile`](../Vagrantfile) pour qu'une nouvelle VM soit prête dès le premier `vagrant up`.
