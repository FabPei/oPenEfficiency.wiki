# Development

This page describes the **public PowerPoint project** in [https://github.com/FabPei/oPenEfficiency](https://github.com/FabPei/oPenEfficiency). It is not a promise that the latest public release contains every change on the source branch.

## Prerequisites and entry points

Use Windows, desktop PowerPoint, the .NET Framework 4.8 SDK/targeting pack and Visual Studio with Office/VSTO development tools. Your Visual Studio version must support the checked-out solution/project format. If it cannot open `oPenEfficiency.slnx`, open `oPenEfficiency/oPenEfficiency.csproj` in a supported environment or update the tooling.

Clone the public repository and check out the branch or release tag you intend to work on:

```powershell
git clone https://github.com/FabPei/oPenEfficiency.git
cd oPenEfficiency
```

The existing technical directory and project names remain `oPenEfficiency`; the product display name is **openEfficiency**.

## Source layout

| Path | Purpose |
| --- | --- |
| `oPenEfficiency/Features/` | Command implementations |
| `oPenEfficiency/Models/` | Models and configuration |
| `oPenEfficiency/Services/` | PowerPoint access and supporting services |
| `oPenEfficiency/UI/` | Feature library, ribbon, dialogs and sidebar |
| `oPenEfficiency/Utils/` | Shared helpers |
| `oPenEfficiency/ThisAddIn.cs` | Add-in lifecycle and host integration |

[Browse the public source](https://github.com/FabPei/oPenEfficiency/tree/main/oPenEfficiency).

## Local development is not release installation

Restore dependencies and build with the required Office tooling. The public `eng/Build.ps1` prepares a temporary self-signed key for technically required VSTO manifest signatures and restores/removes local signing files afterward. Visual Studio development may need its own local manifest certificate. Do not commit private keys or copy a maintainer's key. All project MSI releases remain unsigned; Authenticode signing, paid certificates and company registration are not project requirements or planned release work. Manifest signatures do not establish a Windows-trusted MSI publisher.

Launching/debugging the VSTO project through Visual Studio performs local deployment/registration as configured by its Office tooling. A successful compile alone does not prove that the add-in is registered, enabled or loaded. Save your work and use a separate sample presentation when debugging. Published packages are covered by [Installation](https://github.com/FabPei/oPenEfficiency/wiki/Installation).

## Changes and verification

Use existing PowerPoint access wrappers. Be careful with COM lifetime, startup/shutdown, selection and WPF task-pane/window ownership. Keep feature metadata, help and command wiring consistent with the behavior being changed.

For a pull request, report the checks actually performed and any unrun Office/manual checks. Documentation-only patches need relevant link/example checks; do not claim an application build or host test from a prose review. Read [CONTRIBUTING](https://github.com/FabPei/oPenEfficiency/blob/main/CONTRIBUTING.md).

## Licensing

Project code uses AGPL v3. Keep third-party licenses and attribution separate and intact. Distributing a binary requires matching Corresponding Source under an allowed license method; the preferred editable source and relevant build/install scripts must be included as applicable. A different or older public tree is not a substitute for the version you distribute. [Licensing](https://github.com/FabPei/oPenEfficiency/wiki/Licensing) explains the practical conditions.
