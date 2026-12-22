# Other ways to install

For most people, the quickest way is in the [README](../README.md#install). Use this page if you'd rather upload a zip file or use a terminal, or need help with team plans, updates or removing an old copy.

> [!IMPORTANT]
> **Use one way per app.** Installing twice shows Prompt Master twice. To switch, [remove the old copy](#remove-an-old-copy) first.

## Find your way

| Your situation | Go to |
| --- | --- |
| You want to upload the Claude zip yourself, or want the newest version | [Claude: upload the zip](#claude-upload-the-zip) |
| You use Claude Code with an API key, or want it without Claude chat | [Claude Code: terminal](#claude-code-terminal) |
| You want to upload the ChatGPT skill yourself | [ChatGPT: upload the zip](#chatgpt-upload-the-zip) |
| You want Codex without `$skill-installer` | [Codex: desktop app](#codex-desktop-app) or [terminal](#codex-terminal) |
| You're on a Team, Enterprise or workspace plan | [Team and workspace plans](#team-and-workspace-plans) |
| You already have it and want the new version | [Updating](#updating) |

<p align="center"><img src="../assets/divider.svg" alt="" width="100%" height="27"></p>

<p><img src="../assets/banner-claude.svg" alt="Claude and Claude Code" width="100%" height="44"></p>

## Claude: upload the zip

Upload on the web or desktop app. It reaches Claude Code on the same account too.

1. Download [`prompt-master-claude.zip`](https://github.com/nishkarsh-shah/prompt-master/raw/main/claude/prompt-master-claude.zip).
2. In **Settings → Capabilities**, turn on **Create and edit files**.
3. Open [claude.ai/plugins](https://claude.ai/plugins) (or click **Plugins** in the sidebar), click **Add → Upload plugin** and pick the zip.
4. In a new chat, type `pm help` to check it works.

## Claude Code: terminal

For API key or cloud provider logins, which don't get your Claude chat installs.

**Option 1: link the repo** (Mac or Linux, needs git). Updates with one `git pull`.

<details>
<summary>Mac or Linux commands</summary>

```bash
git clone https://github.com/nishkarsh-shah/prompt-master.git ~/prompt-master
mkdir -p ~/.claude/skills && ln -sfn ~/prompt-master/claude/plugin/skills/prompt-master ~/.claude/skills/prompt-master
```

</details>

**Option 2: download it** (no git). Run it again to update.

<details>
<summary>Mac or Linux command</summary>

```bash
mkdir -p ~/.claude/skills && curl -fsSL -o /tmp/prompt-master-claude.zip https://github.com/nishkarsh-shah/prompt-master/raw/main/claude/prompt-master-claude.zip && unzip -o /tmp/prompt-master-claude.zip -d ~/.claude/skills
```

</details>

<details>
<summary>Windows (PowerShell)</summary>

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Invoke-WebRequest https://github.com/nishkarsh-shah/prompt-master/raw/main/claude/prompt-master-claude.zip -OutFile "$env:TEMP\prompt-master-claude.zip"
Expand-Archive "$env:TEMP\prompt-master-claude.zip" -DestinationPath "$HOME\.claude\skills" -Force
```

</details>

Then type `pm help` in Claude Code to check it works.

<p><img src="../assets/banner-chatgpt.svg" alt="ChatGPT and Codex" width="100%" height="44"></p>

## ChatGPT: upload the zip

1. [Download the skill zip](https://github.com/nishkarsh-shah/prompt-master/raw/main/chatgpt/prompt-master-chatgpt.zip).
2. Open [chatgpt.com/skills](https://chatgpt.com/skills), click **Add → Upload a skill** and pick the zip.
3. In a new chat, type `pm help` to check it works.

Works in Chat and Work, not Codex. No **Upload a skill** option? Your plan or workspace may not allow it.

## Codex: desktop app

In the ChatGPT desktop app, open **Plugins → Add → Add a marketplace**, enter `nishkarsh-shah/prompt-master`, then install Prompt Master from it. Type `pm help` in Codex to check it works.

## Codex: terminal

**Option 1: link the repo** (Mac or Linux, needs git). If you already cloned it for Claude Code, skip the first line.

<details>
<summary>Mac or Linux commands</summary>

```bash
git clone https://github.com/nishkarsh-shah/prompt-master.git ~/prompt-master
mkdir -p ~/.agents/skills && ln -sfn ~/prompt-master/chatgpt/prompt-master ~/.agents/skills/prompt-master
```

</details>

**Option 2: download it** (no git). Run it again to update. For one project only, unzip into that project's `.agents/skills` folder instead.

<details>
<summary>Mac or Linux command</summary>

```bash
mkdir -p ~/.agents/skills && curl -fsSL -o /tmp/prompt-master-chatgpt.zip https://github.com/nishkarsh-shah/prompt-master/raw/main/chatgpt/prompt-master-chatgpt.zip && unzip -o /tmp/prompt-master-chatgpt.zip -d ~/.agents/skills
```

</details>

<details>
<summary>Windows (PowerShell)</summary>

```powershell
New-Item -ItemType Directory -Force "$HOME\.agents\skills" | Out-Null
Invoke-WebRequest https://github.com/nishkarsh-shah/prompt-master/raw/main/chatgpt/prompt-master-chatgpt.zip -OutFile "$env:TEMP\prompt-master-chatgpt.zip"
Expand-Archive "$env:TEMP\prompt-master-chatgpt.zip" -DestinationPath "$HOME\.agents\skills" -Force
```

</details>

Then type `pm help` in Codex to check it works.

<p align="center"><img src="../assets/divider.svg" alt="" width="100%" height="27"></p>

## Team and workspace plans

On Claude Team and Enterprise plans, and on ChatGPT workspace plans, an admin may need to allow plugins or skill uploads first. If you can't see the option, ask your admin.

## Updating

| You installed with | To update |
| --- | --- |
| The Claude or ChatGPT **Add** button | Nothing to do. It updates itself |
| A zip upload (Claude or ChatGPT) | [Remove the old copy](#remove-an-old-copy), then download the new zip and upload it |
| A marketplace in the ChatGPT desktop app | Refresh the marketplace under **Plugins**, then update Prompt Master |
| `$skill-installer` in Codex | Delete `~/.agents/skills/prompt-master`, run the install command again, then restart Codex |
| A linked repo | `git -C ~/prompt-master pull` |
| A terminal download | Run the same command again |

## Remove an old copy

Before switching to a different way, remove the one you have:

- **Claude chat:** open [claude.ai/plugins](https://claude.ai/plugins), find Prompt Master, and remove it.
- **ChatGPT:** open [chatgpt.com/skills](https://chatgpt.com/skills), find Prompt Master, and use its **⋯** menu to remove it.
- **Claude Code terminal:** `rm -rf ~/.claude/skills/prompt-master`
- **Codex:** `rm -rf ~/.agents/skills/prompt-master`
