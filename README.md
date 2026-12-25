<p align="center">
  <img src="assets/swift-mark.svg" width="112" height="112" alt="swiftxzs — Native Windows tools, structural engineering MCP servers, and Android kernels" />
</p>

<h1 align="center">Hi, I'm swift</h1>

<p align="center">
  <strong>Small, fast Windows desktop apps in Rust, structural engineering tools in C#, and Android ROMs that keep old phones useful.</strong><br/>
  No Electron bloat, zero telemetry, direct OS &amp; hardware integration.
</p>

<p align="center">
  <a href="#featured-projects"><img alt="Rust + Win32" src="https://img.shields.io/badge/Rust-Win32%20%2B%20egui-007d8c" /></a>
  <a href="https://github.com/swiftxzs/etabs-sap2000-csibridge-mcp"><img alt="C# .NET 10" src="https://img.shields.io/badge/C%23-.NET%2010%20MCP-6744b2" /></a>
  <a href="https://github.com/swiftxzs/rotmaxxing"><img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-WebView2-1674ca" /></a>
  <a href="https://github.com/swiftxzs/LineageOS_X00I"><img alt="Linux Kernel" src="https://img.shields.io/badge/Android-Linux%204.19-0f766e" /></a>
</p>

<p align="center">
  <a href="#featured-projects"><strong>Featured projects</strong></a> &nbsp;·&nbsp;
  <a href="#project-directory">Directory</a> &nbsp;·&nbsp;
  <a href="#android-for-the-asus-zenfone-4-max">Android &amp; Kernel</a> &nbsp;·&nbsp;
  <a href="#get-involved">Get involved</a>
</p>

![Schematic illustrations of native Rust Windows and USB HID tools, CSI structural engineering MCP workflows, and Linux 4.19 Android porting](assets/swift-showcase.svg)

## Featured projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/swiftxzs/etabs-sap2000-csibridge-mcp"><img src="https://raw.githubusercontent.com/swiftxzs/etabs-sap2000-csibridge-mcp/main/docs/images/csix-showcase.svg" alt="csix — ETABS, SAP2000, and CSiBridge MCP server"></a>
      <h3><a href="https://github.com/swiftxzs/etabs-sap2000-csibridge-mcp">csix</a></h3>
      Local MCP server &amp; CLI connecting Claude Code, Codex, and AI agents directly to <strong>ETABS</strong>, <strong>SAP2000</strong>, and <strong>CSiBridge</strong> via CSI OAPI.
      <br/><br/><code>C# · .NET 10</code> &nbsp;·&nbsp; <a href="https://github.com/swiftxzs/etabs-sap2000-csibridge-mcp/releases/latest"><strong>Download</strong></a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/swiftxzs/rotmaxxing"><img src="https://raw.githubusercontent.com/swiftxzs/rotmaxxing/main/docs/images/rotmaxxing-showcase.svg" alt="RotMaxxing — TikTok and Instagram Windows desktop app"></a>
      <h3><a href="https://github.com/swiftxzs/rotmaxxing">RotMaxxing</a></h3>
      TikTok and Instagram in one ultra-light pure-Rust Windows app (~2 MB) with upgraded PiP, ad blocking, downloads, DMs-only mode, and screen-time limits.
      <br/><br/><code>Rust · egui · TS</code> &nbsp;·&nbsp; <a href="https://github.com/swiftxzs/rotmaxxing/releases/latest"><strong>Download</strong></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/swiftxzs/scorch"><img src="https://raw.githubusercontent.com/swiftxzs/scorch/main/docs/images/scorch-showcase.svg" alt="Scorch — IGNIX F7 Extreme mouse configurator"></a>
      <h3><a href="https://github.com/swiftxzs/scorch">Scorch</a></h3>
      Unofficial pure-Rust Windows settings app for the <strong>IGNIX F7 Extreme</strong> wireless mouse over direct Win32 USB HID — no daemon and no telemetry.
      <br/><br/><code>Rust · Win32 HID</code> &nbsp;·&nbsp; <a href="https://github.com/swiftxzs/scorch/releases/latest"><strong>Download</strong></a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/swiftxzs/MADlad"><img src="https://raw.githubusercontent.com/swiftxzs/MADlad/main/assets/madlad-showcase.svg" alt="MADlad — Madlions Hall-effect keyboard configurator"></a>
      <h3><a href="https://github.com/swiftxzs/MADlad">MADlad</a></h3>
      Native Rust + <code>egui</code> configurator for <strong>Madlions Hall-effect</strong> magnetic keyboards with 0.01 mm Rapid Trigger, SOCD, macros, and volatile RAM auto-switching.
      <br/><br/><code>Rust · egui · HID</code> &nbsp;·&nbsp; <a href="https://github.com/swiftxzs/MADlad/releases/latest"><strong>Download</strong></a>
    </td>
  </tr>
</table>

## Project directory

| Project | Stack | Focus | Latest |
| --- | --- | --- | --- |
| [**csix**](https://github.com/swiftxzs/etabs-sap2000-csibridge-mcp) | `C#` · `.NET 10` | ETABS, SAP2000 &amp; CSiBridge MCP server &amp; CLI | [Releases](https://github.com/swiftxzs/etabs-sap2000-csibridge-mcp/releases/latest) |
| [**RotMaxxing**](https://github.com/swiftxzs/rotmaxxing) | `Rust` · `egui` · `TS` | Lightweight TikTok &amp; Instagram Windows shell | [Releases](https://github.com/swiftxzs/rotmaxxing/releases/latest) |
| [**Scorch**](https://github.com/swiftxzs/scorch) | `Rust` · `Win32 HID` | VortexSeries IGNIX F7 Extreme mouse configurator | [Releases](https://github.com/swiftxzs/scorch/releases/latest) |
| [**MADlad**](https://github.com/swiftxzs/MADlad) | `Rust` · `egui` · `HID` | Madlions Hall-effect keyboard configurator (fork of [OpenMAD](https://github.com/axiren/OpenMAD)) | [Releases](https://github.com/swiftxzs/MADlad/releases/latest) |
| [**LineageOS_X00I**](https://github.com/swiftxzs/LineageOS_X00I) | `Android 11` · `Linux 4.19` | Unofficial LineageOS 18.1 for ASUS ZenFone 4 Max | [Releases](https://github.com/swiftxzs/LineageOS_X00I/releases) |

## Android for the ASUS ZenFone 4 Max

[**LineageOS_X00I**](https://github.com/swiftxzs/LineageOS_X00I) is an unofficial **LineageOS 18.1 (Android 11)** build for the **ZenFone 4 Max / 4 Max Pro (`X00I` / `MSM8937`)**, running a **Linux 4.19** kernel — complete with [flashable builds](https://github.com/swiftxzs/LineageOS_X00I/releases), installation steps, and public [kernel porting notes](https://github.com/swiftxzs/zenfone4max-4.19-port).

## Get involved

Found a bug or have an idea? Open an issue in the project's repository — PRs and hardware reports are always welcome. If any of these tools are useful to you, a star helps other people find them.
