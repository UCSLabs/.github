<div align="center">

# UCS Labs

**Open-source desktop software, written from scratch in Rust.**<br>
The software arm of [UCS Care Group](https://ucscaregroup.co.uk), United Kingdom.

[![Rust](https://img.shields.io/badge/built%20with-Rust-b7410e?logo=rust)](https://www.rust-lang.org)
[![Licence](https://img.shields.io/badge/licence-MIT%20OR%20Apache--2.0-blue)](#how-we-work)
[![Platforms](https://img.shields.io/badge/runs%20on-Windows%20·%20macOS%20·%20Linux%20·%20web-lightgrey)](#our-apps)

</div>

---

We build familiar tools people already know how to use, as clean-room, native apps: no Electron, no web view, no lock-in. Every app is GPU-rendered, also runs in a browser tab through WebAssembly, and treats every action as a command that scripts and AI agents can run too.

Alongside them we build the systems behind the group's care and medical-assistance services.

## Our apps

<table>
<tr>
<td width="50%" valign="top">

<div align="center">

<img src="https://raw.githubusercontent.com/UCSLabs/mailcraft/main/assets/app-icon/hicolor/128x128/apps/io.github.billsecond.mailcraft.png" width="48" alt="MailCraft icon">

### [MailCraft](https://github.com/UCSLabs/mailcraft)

</div>

Mail, calendar, contacts and tasks for Microsoft 365, Outlook.com and IMAP.

[![Release](https://img.shields.io/github/v/release/UCSLabs/mailcraft?include_prereleases&sort=semver&label=)](https://github.com/UCSLabs/mailcraft/releases)
[![Stars](https://img.shields.io/github/stars/UCSLabs/mailcraft?style=flat&label=★)](https://github.com/UCSLabs/mailcraft/stargazers)

**Public beta** · [mailcraft.work](https://mailcraft.work)

</td>
<td width="50%" valign="top">

<div align="center">

<img src="https://raw.githubusercontent.com/UCSLabs/veil/main/crates/veil-app/assets/veil-logo.svg" width="48" alt="Veil icon">

### [Veil](https://github.com/UCSLabs/veil)

</div>

Private video calls, encrypted end to end and peer to peer. Desktop on Windows, macOS and Linux; Android preview.

[![Release](https://img.shields.io/github/v/release/UCSLabs/veil?include_prereleases&sort=semver&label=)](https://github.com/UCSLabs/veil/releases)
[![Stars](https://img.shields.io/github/stars/UCSLabs/veil?style=flat&label=★)](https://github.com/UCSLabs/veil/stargazers)

**Early preview** · not yet security-audited

</td>
</tr>
<tr>
<td width="50%" valign="top">

<div align="center">

### [MetricCraft](https://github.com/UCSLabs/metriccraft)

</div>

Business-intelligence authoring: connect, shape, model data and build interactive reports. DAX results checked against Power BI Desktop.

[![Stars](https://img.shields.io/github/stars/UCSLabs/metriccraft?style=flat&label=★)](https://github.com/UCSLabs/metriccraft/stargazers)

**Pre-alpha** · build from source

</td>
<td width="50%" valign="top">

<div align="center">

### [ProjectCraft](https://github.com/UCSLabs/projectcraft)

</div>

Project scheduling: task sheet, Gantt Chart, links, working calendars and the critical path.

[![Stars](https://img.shields.io/github/stars/UCSLabs/projectcraft?style=flat&label=★)](https://github.com/UCSLabs/projectcraft/stargazers)

**Pre-alpha** · build from source

</td>
</tr>
<tr>
<td colspan="2" valign="top">

<div align="center">

<img src="https://raw.githubusercontent.com/UCSLabs/paramaxis/main/packaging/icon.svg" width="48" alt="Paramaxis icon">

### [Paramaxis](https://github.com/UCSLabs/paramaxis)

</div>

Building information modelling (BIM): draw walls, doors, windows, floors and roofs in plan, then see them in 3D, sections, elevations and schedules.

[![Release](https://img.shields.io/github/v/release/UCSLabs/paramaxis?include_prereleases&sort=semver&label=)](https://github.com/UCSLabs/paramaxis/releases)
[![Stars](https://img.shields.io/github/stars/UCSLabs/paramaxis?style=flat&label=★)](https://github.com/UCSLabs/paramaxis/stargazers)

**Early development**

</td>
</tr>
</table>

The three Craft apps follow the architecture of the [ArtCraft](https://github.com/storytold) family of Craft apps: layered crates, an "everything is a command" engine, an egui front end with shared design tokens, a control channel and an MCP server.

## How we work

- **Clean-room.** Written from public behaviour and documentation, never from someone else's code.
- **Open by default.** Apps are dual-licensed MIT OR Apache-2.0.
- **Quality-managed.** We work to an ISO-aligned quality management system: specs, plans and decision records before code; CI and supply-chain checks on every change.
- **Scriptable.** Anything you can click, a script or an AI agent can run.

## Get involved

Try a build, file an issue, or pick up a [good first issue](https://github.com/search?q=org%3AUCSLabs+label%3A%22good+first+issue%22+state%3Aopen&type=issues). MailCraft is [looking for testers](https://github.com/UCSLabs/mailcraft/issues/11).

Found a security problem? Report it privately through the repository's **Security** tab, not in a public issue.

---

<div align="center">
<sub>UCS Labs is part of UCS Care Group Limited · <a href="https://ucscaregroup.co.uk">ucscaregroup.co.uk</a> · <a href="mailto:hello@ucscaregroup.co.uk">hello@ucscaregroup.co.uk</a></sub>
</div>
