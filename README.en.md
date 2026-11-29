# FrameKit Free for Autodesk Revit

[Русский](README.md)

FrameKit Free is a free edition for designing timber wall framing. Its planned scope includes exterior and interior walls, stud and header settings, opening and joint editors, wall panels and wall-type presets.

**The first installer is in preparation.** Check the [compatibility table](COMPATIBILITY.md) before downloading an installer from [GitHub Releases](https://github.com/enupulta/framekit-free/releases).

![FrameKit Free](images/joint.png)

T-joint editor. The test fixture shows wall B running through the joint and blocks spaced 590 mm apart. Captured from the Free browser test.

![FrameKit Free · Revit 2025.1](images/planned-workspaces.png)

The Floors, Assemblies and Cutting tabs show an “In development” message. Returning to Framing preserves the current view. This screenshot shows the Cutting tab in the embedded WebView2 control in Revit 2025.1 using a sample project.

## Getting started

1. In Revit, open About and compare the full build number with the release's compatibility table.
2. Download Setup.exe and SHA256SUMS.txt from that release. Use `Get-FileHash -Algorithm SHA256 .\filename.exe` in PowerShell to check the installer.
3. Close Revit, run Setup, and select the matching Revit version. Open a copy of a project, select walls and review the framing preview before applying changes.

[Support](SUPPORT.md) · [Security](SECURITY.md) · [Copyright](LICENSE.txt) · [End User License Agreement](EULA-EN.txt)
