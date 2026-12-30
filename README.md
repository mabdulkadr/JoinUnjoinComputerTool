<div align="center">

# 🖥️ Join Unjoin Computer Tool

**WPF GUI for join, disjoin, and cleanup of computer objects in AD and Entra ID**

A small helpdesk window for domain joins, OU selection, AD object deletion, and device status. It turns common PowerShell steps into buttons with clear status colors.

[![PowerShell](https://img.shields.io/badge/PowerShell-5.1%2B-5391FE?style=flat-square&logo=powershell&logoColor=white)](https://learn.microsoft.com/en-us/powershell/)
[![Platform](https://img.shields.io/badge/Windows-10%2F11-0F172A?style=flat-square)](#️-requirements)
[![UI](https://img.shields.io/badge/UI-WPF-3B82F6?style=flat-square&logoColor=white)](#-usage)
[![CI](https://github.com/mabdulkadr/JoinUnjoinComputerTool/actions/workflows/ci.yml/badge.svg)](https://github.com/mabdulkadr/JoinUnjoinComputerTool/actions)
[![License](https://img.shields.io/badge/License-MIT-F59E0B?style=flat-square)](#-license)

</div>

---

## 📋 Overview

Join Unjoin Computer Tool is a PowerShell WPF window for everyday computer object work in Active Directory, Entra ID, and Intune. It handles domain join and disjoin with OU selection, deletion of AD computer accounts, Entra ID join and leave, Intune enrollment, and a live snapshot of device status. Confirmation prompts and colored status indicators keep the risky steps visible.

Two builds ship together. Version 1 (Classic, 2.1.0) includes Intune personal-device enrollment and a broader set of dialogs. Version 2 (Enhanced, 2.5.0) adds credential validation, domain controller reachability checks, and a Message Center with a copyable log. Use v2 for normal support work.

## ✨ Features

### Domain Join and Disjoin

- Join a computer to AD by picking an OU and supplying credentials
- Disjoin a machine and place it in a workgroup, with a restart prompt

### AD Object Deletion

- Version 1 can delete inactive or unwanted computer accounts and warns when the account is still enabled
- Version 2 only allows deletion when the computer account is disabled

### Entra ID and Intune

- Join or leave Microsoft Entra ID with `dsregcmd`
- Version 1 can also start Intune enrollment for a personal device

### Device Information Snapshot

- Shows domain state, IP address, Entra join state, SCCM client, and co-management status
- A refresh button updates the values

### Helpdesk Safety

- Colored status indicators for Active, Inactive, and Needs Attention
- Version 2 validates credentials and checks the domain controller on ports 389 and 88
- Version 2 logs actions in a Message Center with Copy All and Clear

## 📸 Screenshots

![Main window of version 1](Screenshot1.png)

*Version 1, the Classic build.*

![Main window of version 2](Screenshot2.png)

*Version 2, with the Message Center and credential status.*

## ⚙️ Requirements

### Operating System

- Windows 10 / Windows 11 / Windows Server 2016 and later

### PowerShell

- Windows PowerShell **5.1** with WPF (`PresentationFramework`)

### Modules and Permissions

- Version 1 loads the `ActiveDirectory` module for domain operations
- Version 2 uses `System.DirectoryServices.AccountManagement`
- Administrator rights on the local machine, plus AD rights to join, disjoin, and delete computer objects
- Entra ID device registration needs an account allowed to register devices
- The SCCM client is only needed to display co-management status
- An elevated session: domain membership changes need administrator rights

## 🚀 Installation

This repository ships source scripts only — no prebuilt executables are committed. Download or clone the repository:

```powershell
git clone https://github.com/mabdulkadr/JoinUnjoinComputerTool.git
```

Download `JoinUnjoinComputerTool-v2.ps1` unless you need the Classic build. If you need a standalone executable, convert the script with [PSWrap](https://github.com/mabdulkadr/PSWrap) and re-sign the result on your own machine.

## 💻 Usage

Run `Run-GUI.bat` from File Explorer, or start the script from an elevated PowerShell session:

```powershell
.\JoinUnjoinComputerTool-v2.ps1
```

### Typical Workflow

1. Review the device information panel
2. Join or disjoin the computer, or delete a computer object
3. Use the Entra ID controls if the device needs registration changes
4. Refresh the device panel to confirm the result

## 📝 Examples

### Parameters

Both scripts accept the same three parameters. Defaults differ by build.

| Parameter | Type | v1 default | v2 default | Description |
|-----------|------|------------|------------|-------------|
| `DefaultDomainController` | String | `DC01.company.local` | `dc01.example.local` | Domain controller used for AD queries |
| `DefaultDomainName` | String | `company.local` | `example.local` | Domain used for joins and disjoins |
| `DefaultSearchBase` | String | `OU=Computers,DC=company,DC=local` | `OU=Domain Computers,DC=example,DC=local` | OU used as the join target |

```powershell
.\JoinUnjoinComputerTool-v2.ps1 -DefaultDomainController "dc02.contoso.local" -DefaultDomainName "contoso.local"
```

## 🧰 Core Commands

| Command | Purpose | Docs |
|---|---|---|
| `Add-Computer` | Joins the machine to the domain with OU selection | [Microsoft Docs](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/add-computer) |
| `Remove-Computer` | Disjoins the machine and places it in a workgroup | [Microsoft Docs](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/remove-computer) |
| `Get-CimInstance` | Reads `Win32_ComputerSystem` for domain and device state | [Microsoft Docs](https://learn.microsoft.com/en-us/powershell/module/cimcmdlets/get-ciminstance) |
| `dsregcmd` | Joins or leaves Entra ID and reports join state | [Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/devices/troubleshoot-device-dsregcmd) |

## 🗂️ Project Structure

```text
JoinUnjoinComputerTool/
├── JoinUnjoinComputerTool-v1.ps1     # Classic build, version 2.1.0
├── JoinUnjoinComputerTool-v2.ps1     # Enhanced build, version 2.5.0
├── Run-GUI.bat                       # Double-click launcher
├── Screenshot1.png
├── Screenshot2.png
└── README.md
```

## 🛡️ Safety

- Use v2 for daily support. Keep v1 only when you need its Intune enrollment dialog or are debugging it
- Give the helpdesk account only the OU rights it needs. Domain Admin should not be the default
- Deleting an AD object cannot be undone. Check the name twice before confirming
- If a script is blocked, run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Unrestricted -Force`
- For Entra ID failures, check the network and run `dsregcmd /status` by hand. For co-management issues, inspect the `CoManagementFlags` registry value

## 📊 Logging & Exit Codes

Version 2 logs actions in its Message Center with Copy All and Clear. The tool is a GUI and has no exit code contract. It ends when you close the window.

## 📜 Changelog

See [CHANGELOG.md](CHANGELOG.md) for the full release history.

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to propose changes.

## 👤 Author

**Mohammad Abdelkader Omar**
GitHub: [@mabdulkadr](https://github.com/mabdulkadr)
Website: [momar.tech](https://momar.tech)

Tool page: [Join/Unjoin Computer Tool on momar.tech](https://www.momar.tech/p/join-unjoin-computer-tool.html)

## 📄 License

This project is licensed under the [MIT License](LICENSE).

## ⚠️ Disclaimer

This tool is provided as-is with no warranty of any kind. Test in a staging environment before deploying to production. The authors assume no liability for any damage or data loss resulting from its use.

---

<div align="center">

⭐ **If this tool saves you time, star the repo — it helps others find it.**

[Report an Issue](https://github.com/mabdulkadr/JoinUnjoinComputerTool/issues) · [momar.tech](https://momar.tech)

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://www.buymeacoffee.com/mabdulkadrx)

</div>
