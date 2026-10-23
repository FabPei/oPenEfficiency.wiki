# Installation and troubleshooting

## Choose a published version

Use [GitHub Releases](https://github.com/FabPei/oPenEfficiency/releases). Read the notes and use the assets belonging to that release, rather than mixing files from different versions. The current release is [openEfficiency V0.9 - 26.10.23](https://github.com/FabPei/oPenEfficiency/releases/tag/v26.10.23), with an x86/x64 MSI pair and matching `.msi.sha256` files.

## Prerequisites

- Windows desktop PowerPoint; the project targets PowerPoint 2016 and later.
- .NET Framework 4.8 and the [Microsoft Visual Studio Tools for Office runtime](https://aka.ms/vstor_100_150).
- Permission to install Office add-ins on the device. Managed devices may require administrator approval.

PowerPoint for the web and macOS do not load Windows VSTO add-ins. Compatibility targets are not proof that every environment has been verified.

## Install the current MSI package

1. Choose the installer for your **Office bitness**, not Windows bitness: x86 for 32-bit Office, x64 for 64-bit Office.
2. Download the MSI and its matching `.msi.sha256` from the same release. Run `Get-FileHash .\oPenEfficiency-x64-26.10.23.msi -Algorithm SHA256` (or the x86 filename) and compare the result with the checksum file.
3. Save your work and close PowerPoint and Excel. Run the selected MSI and follow the prompts; the Excel companion is optional.
4. Reopen PowerPoint and check for the add-in's ribbon tab or sidebar.

For old June 2026 ClickOnce releases, use the complete ZIP/setup package and that version's deployment instructions; do not mix it with current MSI files.

All openEfficiency MSI releases are deliberately unsigned; there is no planned Authenticode signing or paid certificate requirement. Windows may display **Unknown publisher** or SmartScreen warnings, and managed devices may block unsigned software. Checksums verify bytes, not publisher identity. Required self-signed VSTO manifest signatures are separate and do not sign the MSI. Review any publisher/trust prompt before accepting. Follow organizational policy and do not disable Office security settings to work around a warning.

## If the add-in does not appear

Check PowerPoint's File > Options > Add-ins, including COM Add-ins and Disabled Items. Confirm that you installed the expected version and that required runtimes are present. If Office disabled the add-in after a crash, save a reproducible example before retrying it on a copy of your presentation. Avoid repeatedly re-enabling an add-in that is still failing.

For removal or updates, use the installation entry and instructions belonging to that release; do not mix development registration with a published installer. [Report a problem](https://github.com/FabPei/oPenEfficiency/issues/new/choose) with version, Office bitness and installation details, excluding confidential information.

## Building from source

A repository clone is not an installed add-in, and a compile alone is not a complete installation step. See [Development](https://github.com/FabPei/oPenEfficiency/wiki/Development) for prerequisites, local Visual Studio registration and manifest-signing notes.
