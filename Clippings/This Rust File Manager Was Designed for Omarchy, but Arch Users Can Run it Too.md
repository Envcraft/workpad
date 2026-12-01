---
title: "This Rust File Manager Was Designed for Omarchy, but Arch Users Can Run it Too"
source: "https://itsfoss.com/news/strata-file-manager/"
author:
  - "[[Sourav Rudra]]"
published: 2026-10-14
created: 2026-11-27
description: "Strata is a new offering that can open folders, preview images, and remember the sort order and icon size from previous sessions."
tags:
  - "clippings"
---
[![Warp Terminal](https://itsfoss.com/assets/images/warp.webp)](https://www.warp.dev/?utm_source=its_foss&utm_medium=display&utm_campaign=linux_launch)

A [file manager](https://itsfoss.com/file-managers-linux) is one of the most basic tools a Linux distribution comes with, and desktop environments ship their own, such as Nautilus on GNOME, Dolphin on KDE Plasma, and Nemo on Cinnamon.

It is where people browse folders, move and rename files, preview what is inside them, and clean up any cluttered directories. Thanks to the platform's openness, you can also install more than one file manager on your system and use whichever you prefer.

A new one that has made an appearance recently is [Strata](https://stratafiles.io/?ref=itsfoss.com), which is tailored for [Omarchy](https://itsfoss.com/news/omarchy/) and, to some extent, Arch Linux. Other glibc-based distributions might be able to run it, provided they meet its library requirements.

This file manager is written in Rust with GTK4 and released under **the MIT license**, with its lead developer, Pierre, [announcing its first stable release](https://x.com/l0gicgate/status/2109739837435814207?ref=itsfoss.com) a few hours ago. He claims that in 45 days, the project has picked up over 30 contributors and 700+ commits, with ~300K lines of Rust now in the codebase.

## Strata is Here

[![](https://itsfoss.com/content/images/2026/10/strata-demo.gif)](https://itsfoss.com/content/images/2026/10/strata-demo.gif)

**Sourced from Strata's Git repo.**

It can show folders side by side, so opening one reveals its contents in a new pane to the right while its parents stay visible, like the column view in *macOS Finder*. Icon and list views are available too, and being **a keyboard-first app**, it supports navigation with the arrow keys or the vi-style *h*, *j*, *k*, and *l* keys.

`Ctrl+K` opens a fuzzy search over your *Home* folder and every mounted local drive, which matches file names and paths but not file contents. The [1.0 release](https://github.com/lgse/strata/releases/tag/v1.0.0?ref=itsfoss.com) adds exclusions in *Settings* for skipping folders like `node_modules` or a single directory.

Tabs are another new addition that let any folder be opened in a new tab, with keyboard support for switching/reordering them, and previously open tabs being restored after a restart.

Strata also **stores sort order and icon size per folder**, where one folder can be sorted by date with large icons while another stays alphabetical with small ones, and each opens that way the next time.

Pressing `Space` toggles a preview panel for images, camera RAW files, PDFs, source code, audio, and video.

It **includes a diverse range of themes** too, and an in-app editor lets you create your own and save them as *TOML* files. Code and config files also get language-specific icons based on *Catppuccin*, in brand colors or the theme's accent.

## Install it

[![Gallery Image](https://itsfoss.com/content/images/2026/10/strata-omarchy-installation.png)](https://itsfoss.com/content/images/2026/10/strata-omarchy-installation.png)

[![Gallery Image](https://itsfoss.com/content/images/2026/10/strata-omarchy-ai-agent-installation-1.png)](https://itsfoss.com/content/images/2026/10/strata-omarchy-ai-agent-installation-1.png)

Gallery Image

Strata has an interactive installer for Omarchy and Arch Linux that runs from a single cURL command:

```
curl -fsSL https://raw.githubusercontent.com/lgse/strata/main/install.sh | bash
```

The installer detects the CPU architecture, the *glibc* version, and whether the system runs Omarchy 3 or 4 or Arch Linux. It installs the latest stable release for the current user in `~/.local/bin`.

Optional extras such as a desktop entry, a default folder handler, SMB support, and Omarchy keybindings are also available. You can even feed [Omarchy's onboard AI agent](https://itsfoss.com/news/omarchy-ai-agent-focus/) a [specific prompt](https://github.com/lgse/strata?ref=itsfoss.com#ai-assisted-installation) to get it installed on your computer.

If you just want to check out Strata before committing to it, the project's homepage has [a demo](https://stratafiles.io/?ref=itsfoss.com) that lets you play around with it. Building [from source](https://github.com/lgse/strata?ref=itsfoss.com) is also possible.

[lgse/strata](https://github.com/lgse/strata) githubRust · MIT

The best file manager on Linux

1.7K stars133 forks43 open issuesUpdated 6 hours ago