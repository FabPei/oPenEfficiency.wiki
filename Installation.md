# Installation and troubleshooting

## Choose a published version

Use [GitHub Releases](https://github.com/FabPei/oPenEfficiency/releases). Read the notes and use the assets belonging to that release, rather than mixing files from different versions. The latest release checked on 22 October 2026 is [v2026.06.04.34](https://github.com/FabPei/oPenEfficiency/releases/tag/v2026.06.04.34); it provides a legacy ClickOnce installer ZIP and a setup executable. This wiki update does not introduce a new MSI package or product release.

## Prerequisites

- Windows desktop PowerPoint; the project targets PowerPoint 2016 and later.
- .NET Framework 4.8 and the [Microsoft Visual Studio Tools for Office runtime](https://aka.ms/vstor_100_150).
- Permission to install Office add-ins on the device. Managed devices may require administrator approval.

PowerPoint for the web and macOS do not load Windows VSTO add-ins. Compatibility targets are not proof that every environment has been verified.

## Install the legacy ClickOnce package

1. Save your presentations and close PowerPoint.
2. Download the ZIP from the chosen release and extract the complete package to a local folder.
3. Run the setup included with that package and follow the prompts. Retain associated deployment files; a standalone setup executable may depend on a deployment location or additional files.
4. Reopen PowerPoint and check for the add-in's ribbon tab or sidebar.

Review any publisher/trust prompt before accepting. A file hosted on GitHub is not automatically signed by a trusted publisher. Follow organizational policy and do not disable Office security settings to work around a warning.

## If the add-in does not appear

Check PowerPoint's File > Options > Add-ins, including COM Add-ins and Disabled Items. Confirm that you installed the expected version and that required runtimes are present. If Office disabled the add-in after a crash, save a reproducible example before retrying it on a copy of your presentation. Avoid repeatedly re-enabling an add-in that is still failing.

For removal or updates, use the installation entry and instructions belonging to that release; do not mix development registration with a published installer. [Report a problem](https://github.com/FabPei/oPenEfficiency/issues/new/choose) with version, Office bitness and installation details, excluding confidential information.

## Building from source

A repository clone is not an installed add-in, and a compile alone is not a complete installation step. See [Development](https://github.com/FabPei/oPenEfficiency/wiki/Development) for prerequisites, local Visual Studio registration and manifest-signing notes.
