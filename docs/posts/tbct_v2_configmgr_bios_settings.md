---
date:
    created: 2026-12-10
authors:
    - Phil
categories:
    - "2026"
title: Setting the Supervisor Password and Applying BIOS Settings in a ConfigMgr Task Sequence With the Think BIOS Config Tool V2
---

Using the Lenovo.BIOS.Config PowerShell module in a Configuration Manager child task sequence to set an initial BIOS supervisor password in System Deployment Boot Mode, then apply a Think BIOS Config Tool V2 settings file. Everything runs from a single package that carries the module, the encrypted .ini files, and two small scripts.
<!-- more -->

## Overview

An [earlier post](tbct_v2_intune_svp.md) covered changing an existing supervisor password with Intune. This post uses the same module in a ConfigMgr child task sequence for devices that don't have a supervisor password yet.

A supervisor password can only be set programmatically for the first time while the device is booted in [System Deployment Boot Mode](https://docs.lenovocdrt.com/ref/bios/sdbm/) (SDBM). When the device is booted in SDBM and has no supervisor password, the child task sequence runs these steps:

1. **Set Initial Supervisor Password**: `Set-Svp.ps1` imports `svp.ini` with `Import-LnvPasswordChangeFile`.
2. **Restart Computer**: the new supervisor password takes effect after a restart.
3. **Import BIOS Settings File**: `Import-BiosSettings.ps1` imports `tbcsettings.ini` with `Import-LnvWmiSettings`, authenticating with the new password.

The password step and the settings step stay separate because the restart has to sit between them.

The child task sequence fits two scenarios:

- **Bare metal OSD:** add it to the parent task sequence in WinPE, after the disk is formatted.
- **Existing devices:** deploy it to devices that already run the ConfigMgr client. BitLocker is suspended and resumed around the BIOS changes, and those steps only run in the full OS.

## Prerequisites

- Think BIOS Config Tool V2 and the `Lenovo.BIOS.Config` module on an admin workstation, to generate the .ini files.
- Target devices with **no** supervisor password set, booted in SDBM for the password step.
- A ConfigMgr package (no program required) to hold the module, scripts and .ini files.
- For bare metal OSD, a boot image with PowerShell support (WinPE-PowerShell and its dependencies).

## Build the Package Source

Download the module into the package source folder with `Save-Module`. The scripts load it from the package, so devices don't need to reach the PowerShell Gallery during the task sequence.

```powershell
Save-Module -Name Lenovo.BIOS.Config -Path "\\<SiteServer>\Content\Lenovo.BIOS.Config"
```

**Directory structure**

```
Lenovo.BIOS.Config\
    Lenovo.BIOS.Config\
        1.0.3\
            ├─ Lenovo.BIOS.Config.psd1
            ├─ Lenovo.BIOS.Config.psm1
            └─ ...
    Import-BiosSettings.ps1
    Set-Svp.ps1
    svp.ini
    tbcsettings.ini
```

Both .ini files are created with the Think BIOS Config Tool V2 GUI or the `Lenovo.BIOS.Config` cmdlets.

### Install the Think BIOS Config Tool V2

Install the GUI and the module from the PowerShell Gallery in an elevated PowerShell session:

```powershell
Install-Script 'ThinkBiosConfigUI'
Install-Module 'Lenovo.BIOS.Config'
```

The GUI is also available as a direct download. The current download link is in [Install the GUI](https://docs.lenovocdrt.com/guides/tbct_v2/#install-the-gui) in the Think BIOS Config Tool V2 guide.

Launch the GUI with `ThinkBIOSConfigUI` from an elevated PowerShell session. It imports `Lenovo.BIOS.Config` automatically, or installs it from the PowerShell Gallery if it's missing. Install locations and optional dependencies are covered in [Getting started](https://docs.lenovocdrt.com/guides/tbct_v2/#getting-started) in the Think BIOS Config Tool V2 guide.

### Generate svp.ini

- **GUI:** **Actions** → **Change Password** → leave the current password empty, enter and confirm the new password and an encrypting passphrase → **Create Password Change File**.
- **CLI:** `Export-LnvPasswordChangeFile` prompts for the encrypting passphrase, the current supervisor password and the new supervisor password. Leave the current password empty.

    ```powershell
    Import-Module Lenovo.BIOS.Config -Force

    Export-LnvPasswordChangeFile -FileLocation "<PackageSource>\svp.ini" -Type svp
    ```

The empty current password matches devices that have no supervisor password yet, so one `svp.ini` works on every device imaged in SDBM.

Parameters, prompts and the matching import cmdlet are in the [Password management](https://docs.lenovocdrt.com/guides/tbct_v2/tbc_module_reference/#password-management) section of the module reference.

### Generate tbcsettings.ini

Configure the BIOS settings you want to enforce on a reference device of the target model, then export them with a passphrase:

- **GUI:** **Settings** → **Generate INI** → provide the supervisor password and an encrypting passphrase → choose a folder → **Continue**.
- **CLI:** `Export-LnvWmiSettings -Key` encrypts the supervisor password into the file and prompts for it.

    ```powershell
    Export-LnvWmiSettings -ConfigFile "<PackageSource>\tbcsettings.ini" -Key "MyEncryptionKey"
    ```

    Add `-OnlyChanged` to export only the settings you changed and leave out the defaults.

The first line of `tbcsettings.ini` holds the supervisor password, encrypted with the passphrase. Enter the password `svp.ini` sets. Full syntax is in the [WMI settings operations](https://docs.lenovocdrt.com/guides/tbct_v2/tbc_module_reference/#wmi-settings-operations) section of the module reference.

The rest of the file is one `SettingName,Value` pair per line, using the WMI setting names and values for the model it was exported from. The file in this post was exported without `-OnlyChanged`, so it lists every setting on the reference device, including the ones still at their defaults.

??? example "tbcsettings.ini (excerpt)"

    ```ini
    <EncryptedSupervisorPassword>
    WakeOnLANDock,Enable
    IPv4NetworkStack,Enable
    IPv6NetworkStack,Enable
    UefiPxeBootPriority,IPv4First
    MACAddressPassThrough,Disable
    SecurityChip,Enable
    PhysicalPresenceForTpmClear,Enable
    VirtualizationTechnology,Enable
    VTdFeature,Enable
    SecureBoot,Enable
    Allow3rdPartyUEFICA,Enable
    KernelDMAProtection,Enable
    BootMode,Quick
    BootOrder,USBCD:USBFDD:NVMe0:USBHDD:PXEBOOT:LENOVOCLOUD
    BootOrderLock,Disable
    KeyboardLayout,English_US
    ...
    ```

!!! note
    `-NoKey` exports the settings without an encrypted password. Devices with a supervisor password need the encrypted password in the file, so `Import-BiosSettings.ps1` can authenticate with `$SecretKey` during the task sequence.

!!! tip
    Use the same passphrase for both files. Each script carries its own `$SecretKey` variable, and one shared value is easier to keep in sync.

## The Scripts

Set `$SecretKey` at the top of each script to the passphrase used when generating its .ini file.

!!! tip
    Both scripts and a README with the task sequence layout can be downloaded from my GitHub [here](https://github.com/philjorgensen/ConfigMgr/tree/main/OSD/Lenovo-BIOS-Config).

??? example "Set-Svp.ps1"

    ```powershell
    --8<-- "https://raw.githubusercontent.com/philjorgensen/ConfigMgr/main/OSD/Lenovo-BIOS-Config/Set-Svp.ps1"
    ```

??? example "Import-BiosSettings.ps1"

    ```powershell
    --8<-- "https://raw.githubusercontent.com/philjorgensen/ConfigMgr/main/OSD/Lenovo-BIOS-Config/Import-BiosSettings.ps1"
    ```

Both scripts write their output to the console, which a **Run PowerShell Script** step captures in `smsts.log`.

### How Import-BiosSettings.ps1 Reads the Result

`Import-LnvWmiSettings` reports its outcome in the last line of its output, which starts with `Saving:`. The script captures the full output, writes it to `smsts.log`, and maps that line to an exit code:

| Result from Import-LnvWmiSettings | Meaning | Exit code |
|---|---|---|
| `Saving: Success` | Settings were changed and saved to the BIOS | `3010` |
| `Saving: No settings modified.` | The BIOS already matches the .ini file | `0` |
| Anything else | Wrong passphrase, password mismatch, or a rejected change | `1` |

A device that already has the settings returns `0`, so rerunning the task sequence is safe.

A setting in the .ini file that doesn't exist on the device's model is skipped. The cmdlet logs it as `not found on this machine` and carries on with the rest of the file, so it doesn't affect the exit code.

## Build the Child Task Sequence

![Think BIOS Config child task sequence](https://cdrt.github.io/mk_blog/img/2026/tbct_v2_configmgr_bios_settings/ChildTS.jpg)

### Set Variables

Three **Set Task Sequence Variable** steps each set a variable to `True` when their WMI query condition returns a result. The groups later in the task sequence use these variables as conditions.

| Step | Variable | WMI namespace | Condition query |
|---|---|---|---|
| Set isThink Variable | `isThink` | `root\cimv2` | `SELECT * FROM Win32_ComputerSystemProduct WHERE Version LIKE 'ThinkPad%' OR Version LIKE 'ThinkCentre%' OR Version LIKE 'ThinkStation%'` |
| Set inSDBM Variable | `inSDBM` | `root\WMI` | `SELECT * FROM Lenovo_SystemDeploymentBootMode WHERE CurrentSetting = 'Enable'` |
| Set isSvpSet Variable | `isSvpSet` | `root\WMI` | `SELECT PasswordState FROM Lenovo_BiosPasswordSettings WHERE (PasswordState = 2) OR (PasswordState = 3) OR (PasswordState = 6) OR (PasswordState = 7) OR (PasswordState = 66)` |

The `PasswordState` values in the last query are the states that include a supervisor password.

A variable is only created when its step's condition matches. On a device with no supervisor password, `PasswordState` is `0`, so `isSvpSet` doesn't exist. The **Set Supervisor Password** group checks for exactly that with `isSvpSet not exists`, so it runs only on devices without a supervisor password.

### Steps and Conditions

| Step or group | Type | Condition |
|---|---|---|
| Disable BitLocker | Disable BitLocker | `_SMSTSInWinPE equals false` |
| **Think BIOS Config** (group) | | `isThink equals True` |
| **SDBM Enabled** (group) | | `inSDBM equals True` |
| **Set Supervisor Password** (group) | | `isSvpSet not exists` |
| Set Initial Supervisor Password | Run PowerShell Script | |
| Restart Computer | Restart Computer | |
| **Set BIOS Settings** (group) | | None; the parent **Think BIOS Config** group's condition applies |
| Import BIOS Settings File | Run PowerShell Script | |
| Restart Computer - Full OS | Restart Computer | `_SMSTSInWinPE equals false` |
| Restart Computer - WinPE | Restart Computer | `_SMSTSInWinPE equals true` |
| Resume Bitlocker | Run Command Line | `_SMSTSInWinPE equals false` |

The two **Run PowerShell Script** steps use these settings:

| Setting | Set Initial Supervisor Password | Import BIOS Settings File |
|---|---|---|
| Package | Lenovo.BIOS.Config package | Lenovo.BIOS.Config package |
| Script name | `Set-Svp.ps1` | `Import-BiosSettings.ps1` |
| PowerShell execution policy | Bypass | Bypass |
| Success codes | `0 3010` | `0 3010` |

Exit code `3010` counts as success in a task sequence and doesn't restart the device, so each script is followed by its own **Restart Computer** step. After the settings import, the Full OS restart returns to the installed operating system and the WinPE restart returns to the boot image, so the parent task sequence continues where it left off.

**Disable BitLocker** suspends the BitLocker protectors on data drives first, then the OS drive, so the BIOS changes and restarts don't trigger BitLocker recovery. **Resume Bitlocker** is a **Run Command Line** step that runs `manage-bde -on %SystemDrive%` with success codes `0 3010` to turn protection back on. It assumes devices in the field already have an encrypted OS drive.

!!! note
    The BitLocker steps only run in the full OS. On a bare metal deployment the disk has just been formatted, so there is no BitLocker protection to suspend.

## Results

Both scripts log to `smsts.log`, so CMTrace shows the outcome of each one.

### Set Initial Supervisor Password

`Import-LnvPasswordChangeFile` reports each stage of the change. All three stages return `Success` and the script exits with `3010`. This run is from WinPE during a bare metal deployment, so the log is at `X:\Windows\TEMP\SMSTSLog\smsts.log`.

![smsts.log showing the supervisor password stages returning Success](https://cdrt.github.io/mk_blog/img/2026/tbct_v2_configmgr_bios_settings/SetSvp.jpg)

### Import BIOS Settings File

`Import-LnvWmiSettings` first confirms it found the encrypted password on the first line of `tbcsettings.ini`. It then logs a result for the settings it changed, followed by the `Saving:` line the script reads.

![smsts.log showing changed BIOS settings, a skipped setting and Saving: Success](https://cdrt.github.io/mk_blog/img/2026/tbct_v2_configmgr_bios_settings/SetBiosSettings.jpg)

Each logged line maps back to a line in `tbcsettings.ini`:

| tbcsettings.ini | smsts.log |
|---|---|
| `KeyboardBeep,Disable` | `KeyboardBeep Disable Success` |
| `FingerprintPredesktopAuthentication,Disable` | `FingerprintPredesktopAuthentication Disable Success` |
| `UserPresenceSensing,Disable` | `UserPresenceSensing Disable Success` |
| `Allow3rdPartyUEFICA,Enable` | `Allow3rdPartyUEFICA Enable Success` |
| `WSD_HapticsTouchpad,Keep` | `WSD_HapticsTouchpad Keep WSD_HapticsTouchpad not found on this machine` |

The other settings in the file are BIOS defaults that already matched the device, so they weren't changed and don't appear in the log. `WSD_HapticsTouchpad` doesn't exist on this model and was skipped, and the import still finished with `Saving: Success` and exit code `3010`.

## Final Notes

- **SDBM:** The password group only runs while the device is booted in SDBM. A device that isn't in SDBM skips it and goes straight to the settings import.
- **Password match:** `tbcsettings.ini` must contain the password the device has when the import runs. If the password step fails or the restart is skipped, the import fails with exit code `1` and the reason is in `smsts.log`.
- **Mixed models:** Settings a model doesn't support are skipped, so one `tbcsettings.ini` can target several models. Check `smsts.log` for `not found on this machine` to see which settings a model skipped.
- **Retry limit:** Repeated attempts with the wrong passphrase or password can trigger a "Security password retry count exceeded" prompt on the next boot. Validate both .ini files on one device first.
- **Passphrase storage:** `$SecretKey` is plain text in each script. Restrict access to the package source and its distribution point content accordingly.
- **Content updates:** After changing a script or .ini file, run **Update Distribution Points** on the package.
- **Testing:** Validate the full sequence in a lab before production use.
