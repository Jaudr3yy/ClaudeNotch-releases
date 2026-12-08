<p align="center">
  <img src="assets/icon.png" width="128" alt="ClaudeNotch icon">
</p>

<h1 align="center">ClaudeNotch</h1>

<p align="center">
  <b>Your Claude Code dashboard, tucked into the MacBook notch.</b><br>
  Hover the notch to see today's tokens, your plan limits and every running session.<br>
  Open a new Claude tab in one click.<br>
  Also on Windows, where it drops from the top of the screen.
</p>

<p align="center">
  <a href="https://github.com/Jaudr3yy/ClaudeNotch-releases/releases/latest/download/ClaudeNotch.dmg">
    <img src="https://img.shields.io/badge/Download_for_macOS-D97757?style=for-the-badge&logo=apple&logoColor=white" height="48" alt="Download for macOS">
  </a>
  <a href="https://github.com/Jaudr3yy/ClaudeNotch-releases/releases/download/windows-v1.0.0/ClaudeNotch-Setup-1.0.0.exe">
    <img src="https://img.shields.io/badge/Download_for_Windows-111?style=for-the-badge" height="48" alt="Download for Windows">
  </a>
</p>

<p align="center">
  <a href="https://github.com/Jaudr3yy/ClaudeNotch-releases/releases/latest"><img src="https://img.shields.io/github/v/release/Jaudr3yy/ClaudeNotch-releases?style=flat-square&label=version&color=D97757" alt="Latest version"></a>
  <img src="https://img.shields.io/badge/macOS-14%2B-111?style=flat-square&logo=apple" alt="macOS 14 or later">
  <img src="https://img.shields.io/badge/Apple_Silicon-native-111?style=flat-square" alt="Apple Silicon">
  <img src="https://img.shields.io/badge/notarized-by_Apple-111?style=flat-square" alt="Notarized by Apple">
  <img src="https://img.shields.io/badge/updates-automatic-111?style=flat-square" alt="Automatic updates">
</p>

<p align="center">
  <img src="assets/hero.png" width="760" alt="ClaudeNotch: a black panel dropping out of the MacBook notch, showing today's Claude Code tokens, plan limits and running sessions">
</p>

---

## ✨ What it does

| Feature | |
| --- | --- |
| 📊 **Today at a glance** | Tokens, replies and cache reads for today, the last 5 hours and the week, with a 7-day bar chart. |
| ⏱️ **Plan limits** | Your 5-hour, weekly and per-model limits with time until each resets. **Refresh** re-checks them; **Set up** has Claude connect live numbers for you. |
| 🟠 **Running sessions** | Every Claude Code session, in Terminal or the Claude app, with its folder and whether it's busy or idle. Click one to jump straight to it. Hide Claude app sessions if you only want Terminal. |
| ⚡ **One click away** | **New Terminal** opens a fresh window; **New Claude tab** adds a tab running `claude` to the Terminal window you already have open. |
| 🫥 **Out of the way** | Lives in the notch: no Dock icon, no menu bar clutter. Optional *Open at login*. |
| 🔄 **Updates itself** | New versions download quietly and install the next time it quits. |

## 📦 Install

1. **[Download ClaudeNotch.dmg](https://github.com/Jaudr3yy/ClaudeNotch-releases/releases/latest/download/ClaudeNotch.dmg)** and open it.
2. Drag **ClaudeNotch** onto the **Applications** folder next to it, then open it from Applications.
3. Move your pointer to the notch. That's it.

The first time you use the tab buttons, macOS asks to let ClaudeNotch use **Accessibility** and control **Terminal**. Allow both; it only needs them for opening and switching tabs.

> [!TIP]
> Open it from Applications, not straight from Downloads, so automatic updates can replace it.

### Requirements

- A MacBook with a notch, on **Apple Silicon**, running **macOS 14 Sonoma** or later
- **[Claude Code](https://claude.com/claude-code)**, used in the built-in **Terminal** app

### Windows

1. **[Download the Windows installer](https://github.com/Jaudr3yy/ClaudeNotch-releases/releases/download/windows-v1.0.0/ClaudeNotch-Setup-1.0.0.exe)** and run it. It installs for your account and opens straight away.
2. Rest your pointer on the small black tab at the top centre of your main screen.

Windows may say it **protected your PC**, because the installer isn't signed yet: click **More info**, then **Run anyway**. Updates install by themselves after that.

New tabs and windows open in **Windows Terminal** (PowerShell if it isn't installed). Clicking a session brings its window to the front; Windows Terminal can't be told which tab, so you may need to pick the tab yourself. Needs 64-bit **Windows 10 or 11** and **[Claude Code](https://claude.com/claude-code)**.

## 🤖 Ask your agent for help

### Live plan limits

Out of the box, plan limits come from what Claude Code last cached, which only refreshes when you run `/usage`. For live numbers, ClaudeNotch reads them from Claude Code's status line. Paste this into Claude Code and it sets everything up for you:

```text
Set up live plan limits for ClaudeNotch (a Mac app that reads ~/.claude/notch-status.json).

1. Create ~/.claude/notch-statusline.sh with exactly this content and make it executable:

#!/bin/sh
# Saves Claude Code's status line input (it includes rate_limits) for ClaudeNotch.
umask 077
out="$HOME/.claude/notch-status.json"
cat > "$out.$$" && mv "$out.$$" "$out"

2. In ~/.claude/settings.json, set "statusLine" to
   { "type": "command", "command": "~/.claude/notch-statusline.sh" }
   and keep every other setting as it is.

3. If I already have a statusLine, don't drop it: change the script so it saves the
   input to the file AND pipes the same input to my existing command, so my status
   line keeps showing what it shows now. Tell me what you changed.
```

Within a minute of your next Claude Code reply, the panel says **Plan limits · checked just now**.

## 🔒 Privacy

Everything ClaudeNotch shows is read from files Claude Code already keeps on your computer, in `~/.claude`. It never reads your login, never sends your usage anywhere, and has no analytics. The only thing it fetches is the update feed from this repository.

## 🧹 Uninstall

Quit it from the panel, then drag **ClaudeNotch** from Applications to the Trash (on Windows: **Settings → Apps → Installed apps → ClaudeNotch → Uninstall**). If you set up live limits, remove the `statusLine` entry from `~/.claude/settings.json`.

---

<p align="center">
  <sub>An independent project. Not made by or affiliated with Anthropic. Claude and Claude Code are trademarks of Anthropic.</sub>
</p>
