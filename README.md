<p align="center">
  <img src="assets/hero.png" width="760" alt="ClaudeNotch: a black panel dropping out of the MacBook notch, showing today's Claude Code tokens, plan limits and running sessions">
</p>

<h1 align="center">ClaudeNotch</h1>

<p align="center">
  <b>Your Claude Code dashboard, tucked into the MacBook notch.</b><br>
  Hover the notch to see today's tokens, your plan limits and every running session.<br>
  Open a new Claude tab in one click.
</p>

<p align="center">
  <a href="https://github.com/Jaudr3yy/ClaudeNotch-releases/releases/latest/download/ClaudeNotch.zip">
    <img src="https://img.shields.io/badge/Download_for_macOS-D97757?style=for-the-badge&logo=apple&logoColor=white" height="48" alt="Download for macOS">
  </a>
</p>

<p align="center">
  <a href="https://github.com/Jaudr3yy/ClaudeNotch-releases/releases/latest"><img src="https://img.shields.io/github/v/release/Jaudr3yy/ClaudeNotch-releases?style=flat-square&label=version&color=D97757" alt="Latest version"></a>
  <img src="https://img.shields.io/badge/macOS-14%2B-111?style=flat-square&logo=apple" alt="macOS 14 or later">
  <img src="https://img.shields.io/badge/Apple_Silicon-native-111?style=flat-square" alt="Apple Silicon">
  <img src="https://img.shields.io/badge/notarized-by_Apple-111?style=flat-square" alt="Notarized by Apple">
  <img src="https://img.shields.io/badge/updates-automatic-111?style=flat-square" alt="Automatic updates">
</p>

---

## ✨ What it does

| Feature | |
| --- | --- |
| 📊 **Today at a glance** | Tokens, replies and cache reads for today, the last 5 hours and the week, with a 7-day bar chart. |
| ⏱️ **Plan limits** | Your 5-hour and weekly usage with time until each resets. |
| 🟠 **Running sessions** | Every open Claude Code session, its folder and whether it's busy or idle. Click one to jump to its Terminal tab. |
| ⚡ **One-click tabs** | **New tab** and **New Claude tab** open straight into Terminal. |
| 🫥 **Out of the way** | Lives in the notch: no Dock icon, no menu bar clutter. Optional *Open at login*. |
| 🔄 **Updates itself** | New versions download quietly and install the next time it quits. |

## 📦 Install

1. **[Download ClaudeNotch.zip](https://github.com/Jaudr3yy/ClaudeNotch-releases/releases/latest/download/ClaudeNotch.zip)** and unzip it.
2. Drag **ClaudeNotch.app** into **Applications**, then open it from there.
3. Move your pointer to the notch. That's it.

The first time you use the tab buttons, macOS asks to let ClaudeNotch use **Accessibility** and control **Terminal**. Allow both; it only needs them for opening and switching tabs.

> [!TIP]
> Open it from Applications, not straight from Downloads, so automatic updates can replace it.

### Requirements

- A MacBook with a notch, on **Apple Silicon**, running **macOS 14 Sonoma** or later
- **[Claude Code](https://claude.com/claude-code)**, used in the built-in **Terminal** app

## 📈 Live plan limits (optional)

Out of the box, plan limits come from what Claude Code last cached, which refreshes when you run `/usage`. For live numbers, let Claude Code hand them to ClaudeNotch through its status line:

```bash
cp ~/Downloads/ClaudeNotch/statusline.sh ~/.claude/notch-statusline.sh
chmod +x ~/.claude/notch-statusline.sh
```

Then add this to `~/.claude/settings.json`:

```json
"statusLine": { "type": "command", "command": "~/.claude/notch-statusline.sh" }
```

> [!NOTE]
> This replaces any status line you already have, and it prints nothing, so Claude Code's status line goes blank.

## 🔒 Privacy

Everything ClaudeNotch shows is read from files Claude Code already keeps on your Mac, in `~/.claude`. It never reads your login, never sends your usage anywhere, and has no analytics. The only thing it fetches is the update feed from this repository.

## 🧹 Uninstall

Quit it from the panel, then drag **ClaudeNotch** from Applications to the Trash. If you set up live limits, remove the `statusLine` entry from `~/.claude/settings.json`.

---

<p align="center">
  <sub>An independent project. Not made by or affiliated with Anthropic. Claude and Claude Code are trademarks of Anthropic.</sub>
</p>
