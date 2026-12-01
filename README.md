<h1 align="center">OmniGet</h1>

<p align="center">
  <img src="assets/readme/loop-mcp-hero.gif" alt="Loop, the OmniGet mascot, rides an orange plug like a rocket while its cables reach three terminal windows" width="820" />
</p>

<h3 align="center">Your coding agent, on your own computer and your own accounts.</h3>

<p align="center">
  A local MCP server that lets Claude Code, Codex, Cursor or Gemini CLI download, convert, read your chats and feeds, and tidy your computer.<br/>
  Also a downloader for video, music and the courses you bought. Free, open source, and everything stays on your machine.
</p>

<p align="center">
  <sub>Free and open source · No account · Runs on your computer · macOS build notarized by Apple · SHA-256 for every file</sub>
</p>

<p align="center">
  This is the original OmniGet. Official builds come only from this repository and getomniget.com; forks with similar names are separate projects.
</p>

---
## Install

<p align="center">
  <img src="assets/readme/loop-install.webp" alt="Loop hands over an orange parcel with a green check mark, in front of a desktop, a laptop and an old terminal" width="820" />
</p>

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [omniget-x64-setup.exe](../../releases) | Run installer → launch OmniGet |
| **Linux x64** | [omniget-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [omniget-macOS-arm64.dmg](../../releases) | Open DMG → drag to Applications |
| **macOS Intel** | [omniget-macOS-x64.dmg](../../releases) | Open DMG → drag to Applications |

The macOS build is signed with a Developer ID and notarized by Apple, so it opens like any other app. If Gatekeeper calls an older copy "damaged", install the current version.

On Windows the installer is not signed yet, so SmartScreen shows a blue box once. Click **More info**, then **Run anyway**.

A few antivirus engines flag new unsigned Windows builds by mistake. Compare the file's SHA-256 with `SHA256SUMS`, then report the false positive to the vendor. Do not turn your antivirus off.

## Connect in one minute

<p align="center">
  <img src="assets/readme/loop-connect.webp" alt="Loop slams a green button with a check mark; a locked cable links it to a terminal" width="820" />
</p>

**1.** Open OmniGet.

**2.** Paste this line into Claude Code, Codex, Gemini CLI, Cursor or any agent that can run a command:

```text
Connect to OmniGet: run curl -s "http://127.0.0.1:47720/connect" and follow the steps.
```

**3.** OmniGet comes to the front with the tool's name and a short code. Check the code and click **Allow**.

OmniGet writes its server and a private token into that tool's own config. Restart the tool and the OmniGet tools are there. Prefer buttons? **Settings → AI & agents → Connect to other apps** does the same: name the AI, pick what it can do and copy the prompt. The same form connects an AI that runs in the cloud, such as ChatGPT, Claude on the web or Grok: pick **In the cloud**.

<p align="center">
  <img src="assets/readme/mcp-connect.webp" alt="The Connect to other apps section in Settings: a name for the AI, On this computer or In the cloud, what it can do, and one button that creates the access and copies the prompt" width="860" />
</p>

Only on Claude Code? The plugin takes three commands and fetches and transcribes links without the desktop app. The last one installs yt-dlp and FFmpeg if they are missing:

```text
/plugin marketplace add tonhowtf/omniget
/plugin install omniget@omniget
/omniget:setup
```

Then just ask:

```text
Download this playlist as audio and tell me when every file is done: <url>
Here are 12 links. Queue them, wait, and tell me which failed and why.
Turn this folder into one file I can paste into a prompt, under 50k tokens.
What is using port 3000? Stop it.
Read today's messages in my study group chat and list what I still have to answer.
Download every lesson of this course in order and tell me which ones were skipped: <url>
```

<p align="center">
  <img src="assets/readme/agent-download.gif" alt="An agent asks OmniGet for two films from the Internet Archive; the Downloads screen shows each one go from queued to complete" width="800" />
</p>

---

## What your agent can do

<p align="center">
  <img src="assets/readme/loop-tools.webp" alt="Loop opens a red toolbox and a wrench, film, music note, magnifier, broom, camera and microphone fly out toward a terminal" width="820" />
</p>

| | |
|---|---|
| **Downloads** | Queue one link or twenty, list formats, wait, pause, retry, read the diagnosis when one fails |
| **Whole sites and courses** | Drive the built-in browser, read a page within a token budget, download a course in order, write a connector for a new site |
| **Files and media** | Convert, read finished files, search your book library |
| **Developer tools** | Folder to one prompt-ready file, page to clean Markdown, a site crawled into files, a pool of rotating proxies, HTTP requests, ports, JSON, JWT, hashes, regex, FTP and SFTP |
| **Chats and feeds** | Read and reply in your linked chats and social feeds, with your own session |
| **Agents** | List workspaces, start and follow jobs, read diffs, see pending approvals, drive the Canvas |
| **Memory** | Recall and teach what the app remembers between sessions |
| **Your computer** | Scan for junk and plan a cleanup; running it waits for your click |

Results come back as structured data, long ones are cut to a limit and saved to a file, and every error says what to do next.

---

## Keep what is yours

<p align="center">
  <img src="assets/readme/loop-courses.webp" alt="Loop carries a stack of numbered lessons, books and a PDF toward a laptop with a folder on its screen" width="820" />
</p>

OmniGet started as a way to keep the courses people had paid for, and it still does that.

- **Courses you bought.** Open the course in the built-in browser, sign in with your own account and tick the lessons. They come down in order, with their subtitles and documents. Run it again later and only what is missing is downloaded.
- **Watch them offline.** Video Player turns the folder into a course: subfolders become modules, PDFs and code stay attached to their lesson, and it remembers the lesson you stopped on.
- **Or ask your agent.** The same downloader is a set of MCP tools, so `download this course in order` is one sentence.
- **Your files, your disk.** Everything lands in a folder you choose, in formats any player opens. No account, no cloud copy, nothing to renew.
- **Your own session.** OmniGet opens only what your login already opens. Lessons with copy protection stay in the list, marked **Protected**, and are skipped.

Step by step in the Global Downloader guide.

---

## Configure it by hand

The server speaks MCP over HTTP at `http://127.0.0.1:47720/mcp`. Create a connection in **Settings → AI & agents → Connect to other apps → More options** to get a token and a ready-made snippet for your tool.

<details>
<summary><b>Claude Code</b></summary>

```bash
read -rs OMNIGET_MCP_TOKEN && export OMNIGET_MCP_TOKEN
claude mcp add --transport http --scope project omniget http://127.0.0.1:47720/mcp \
  --header 'Authorization: Bearer ${OMNIGET_MCP_TOKEN}'
```

</details>

<details>
<summary><b>Cursor</b> (<code>.cursor/mcp.json</code>)</summary>

```json
{
  "mcpServers": {
    "omniget": {
      "url": "http://127.0.0.1:47720/mcp",
      "headers": { "Authorization": "Bearer YOUR_TOKEN" }
    }
  }
}
```

</details>

<details>
<summary><b>VS Code</b> (<code>.vscode/mcp.json</code>)</summary>

```json
{
  "servers": {
    "omniget": {
      "type": "http",
      "url": "http://127.0.0.1:47720/mcp",
      "headers": { "Authorization": "Bearer YOUR_TOKEN" }
    }
  }
}
```

</details>

<details>
<summary><b>Codex</b> (<code>~/.codex/config.toml</code>)</summary>

```toml
[mcp_servers.omniget]
url = "http://127.0.0.1:47720/mcp"
http_headers = { Authorization = "Bearer YOUR_TOKEN" }
```

</details>

<details>
<summary><b>Claude Desktop and other stdio-only clients</b></summary>

`omniget-mcp` ships with every release and bridges stdio to the running app.

```json
{
  "mcpServers": {
    "omniget": {
      "command": "omniget-mcp",
      "env": {
        "OMNIGET_MCP_URL": "http://127.0.0.1:47720/mcp",
        "OMNIGET_MCP_TOKEN": "YOUR_TOKEN"
      }
    }
  }
}
```

</details>

<details>
<summary><b>It does not connect</b></summary>

- **`APP_NOT_RUNNING`**: open OmniGet and keep the server on in **Settings → AI & agents**.
- **`UNAUTHORIZED` or 401**: the token is missing or was revoked. Create a connection again and paste the new snippet.
- **A tool is missing**: the connection does not have that permission. Tick it under **More options**.
- **Port in use**: OmniGet tries 47720 to 47729; the settings page shows the one in use.

</details>

---

## You stay in control

<p align="center">
  <img src="assets/readme/loop-privacy.webp" alt="Loop sits on a closed laptop holding a key, in front of a shield with a padlock" width="820" />
</p>

- **Local only.** The server listens on `127.0.0.1` and refuses requests from web pages.
- **A token per tool.** Each connection has its own token and only the permissions you tick. Revoke one without touching the others.
- **Your click, not the agent's.** New connections, cleanups and anything written to your Telegram account wait for you in the OmniGet window. Other messages and posts on your accounts wait too when **Ask me first** is on; it is off by default. An agent can never approve its own request.
- **Secrets stay put.** Cookies, tokens and keys are never returned to an agent.
- **No account, no telemetry** about what you download. OmniGet goes online for the sites you ask for, for updates, and for the model provider you configured.

---

## The Canvas

<p align="center">
  <img src="assets/readme/loop-canvas.webp" alt="Loop holds four colored cords that reach four terminal windows around it" width="820" />
</p>

A board where Claude Code, Codex, Gemini CLI, OpenCode or a local model run side by side in terminals. Draw a cord and two agents can talk. Turn on **Lead Mode** and one agent recruits and coordinates the others. Usage limits for each account sit on the edge of the screen.

<p align="center">
  <img src="assets/readme/canvas.webp" alt="The Canvas with an agent terminal that fixed a failing test, a second terminal showing the test passing and a note with the plan, joined by cords" width="860" />
</p>

---

## The downloader

<p align="center">
  <img src="assets/readme/loop-downloader.webp" alt="A chain link breaks and a clapperboard, a music note, a photo and books fly toward Loop, who catches them" width="820" />
</p>

Paste a link, pick a quality, press Enter.

<p align="center">
  <img src="assets/readme/paste-link.gif" alt="A link is pasted on the Home screen, the video card appears, Download video is clicked and the Downloads page shows it finish" width="860" />
</p>

No link yet? Type a few words in the same bar to search videos.

<p align="center">
  <img src="assets/readme/link-card.webp" alt="The Home screen after a link is pasted: the video title and length, a Download video button and the choice between Auto, Audio only and Video without sound" width="860" />
</p>

**Quality and more** opens the rest: audio only or video without sound, the audio language when the video has more than one, the folder, only a section of the video, or a time to start later.

<p align="center">
  <img src="assets/readme/downloads.webp" alt="The Downloads page with three finished downloads, each with Open and Show in folder" width="860" />
</p>

| | |
|---|---|
| **Video and audio** | Own extractors for YouTube, Instagram, TikTok, X, Reddit, Bilibili, Twitch, Vimeo and more, plus every site yt-dlp supports. Up to 4K, with a **Most compatible** video format in Settings for players that cannot open newer codecs, or audio as M4A, MP3, Opus, FLAC, WAV |
| **Galleries** | Whole galleries and profiles through gallery-dl |
| **Files** | Magnet links and `.torrent`, direct links in parallel chunks, HLS streams, live recordings |
| **Telegram** | Messages, albums, ranges and whole chats with your own account |
| **The queue** | Resume, retry with backoff, rules per site, followed channels, a speed limit, a pool of proxies, survives a restart |
| **Browser extension** | Chrome, Edge, Brave and Firefox: send a page or its media to OmniGet with your login |

yt-dlp, FFmpeg, aria2 and gallery-dl install and update themselves. No Python, no PATH, no terminal.

---

## Tools

<p align="center">
  <img src="assets/readme/tools-hub.webp" alt="The Tools page with cards grouped by Media and Download" width="860" />
</p>

| | |
|---|---|
| **Media** | Music · Video Player · Tube Player · Read · Photos |
| **Download** | Built-in Browser · Telegram |
| **Create** | Converter · PDF · Remove Background · Capture · Studio · Dictation |
| **Design** | Palette · Fonts · Icons · Motion · Board · Components |
| **Social** | Phone Chats · Server Chats · Short Posts · Photo Feed · Clip Feed · Forums · Pin Boards · Code Hub · Research |
| **Developer** | DevTools · Repo to Prompt · Scrape · API |
| **System** | Transfer · System Cleaner |

<p align="center">
  <img src="assets/readme/cleaner.webp" alt="The System Cleaner showing the junk found, by category" width="860" />
</p>

System Cleaner scans, shows a plan, and runs only after you approve. Files go to a quarantine or the Trash, and **History** undoes it.

---

## Quick tools

<p align="center">
  <img src="assets/readme/loop-quick-tools.webp" alt="Loop hangs upside down from a menu bar and holds open a small panel with six round buttons" width="820" />
</p>

<p align="center">
  <img src="assets/readme/quick-tools.webp" alt="The Quick tools panel: Paste link, Capture, Dictation, Palette, Ports and Cleaner, keep awake, CPU, memory, disk and network, the busiest processes and the output volume" width="380" />
</p>

Loop sits in your menu bar or tray. One click on the icon opens a small panel: paste a link to download, keep the computer awake, clipboard history, saved snippets, a live system monitor, the volume, and shortcuts to capture, dictation, the color picker, ports and the cleaner. On Windows, macOS and Linux; each system shows only what works there. With the panel closed, only what you turned on keeps running.

---
## FAQ

<p align="center">
  <img src="assets/readme/loop-faq.webp" alt="Loop reads a blue book under a light bulb while question marks around it turn into check marks" width="820" />
</p>

### What is OmniGet?

A free, open source desktop app for Windows, macOS and Linux. Its main part is a local MCP server that gives your coding agent a toolbox for downloads, media, files, your chats and your computer. It is also a downloader on its own: paste a link, get the file, or keep an offline copy of a course you bought.

### Is OmniGet free?

Yes. It is licensed under GPL-3.0, needs no account and has no telemetry about what you download.

### Do I need an AI agent to use OmniGet?

No. Paste a link on the Home screen and the file comes down; nothing else has to be set up. If you only want the downloader, **Settings → Appearance → Downloads only** hides Tools and the Canvas.

### Do I need an API key or a paid plan?

No. Downloads, the tools and the MCP server work with no key and no subscription. An agent you connect runs on its own account, the one you already use in Claude Code, Codex or Cursor. A key is only asked for the optional parts that call a model or a paid service themselves, such as summaries, and you choose the provider.

### Which AI agents work with OmniGet?

Claude Code, Codex, Gemini CLI, Cursor and VS Code connect to the MCP server over HTTP. Claude Desktop and other stdio-only clients use the `omniget-mcp` adapter that ships with every release. See Connect in one minute above.

### Can ChatGPT, Claude on the web or Grok use it?

Yes. In **Settings → AI & agents → Connect to other apps**, pick **In the cloud** when you create the access, then paste the prompt into that AI.

### Can an agent act on my computer without asking me?

Only inside the permissions you ticked for that connection. The server listens on `127.0.0.1` only and each connection has its own token. A new connection, a cleanup and anything written to your Telegram account always wait for your click in the OmniGet window. Other messages and posts on your accounts wait too when **Ask me first** is on in the connection settings; it is off by default, so turn it on if you grant those permissions. An agent can never approve its own request. See You stay in control above.

### Do I need to install yt-dlp, FFmpeg or Python?

No. OmniGet installs and updates yt-dlp, FFmpeg and gallery-dl by itself, and checks the hash of each tool before using it.

### Where do my files go?

To the folder set in **Settings → Downloads → Where files go**. You can also be asked for a folder on every download, and have files sorted into one folder per site.

### Can I get only the audio, or only a part of a video?

Yes. After you paste a link, **Quality and more** has audio only, video without sound, the audio language when the video has more than one, and a start and end time to keep only a section.

### Which sites can OmniGet download from?

YouTube, Instagram, TikTok, X, Reddit, Bilibili, Twitch and Vimeo have their own extractors, and every site yt-dlp supports works too. It also takes galleries through gallery-dl, magnet links and `.torrent` files, and direct links.

### Does OmniGet download online courses?

Yes, the ones your own account can open. Open the course in the built-in browser, sign in and pick the lessons; lessons with copy protection are marked **Protected** and skipped. See Keep what is yours above.

### Does OmniGet bypass DRM or paywalls?

No. It downloads what your own session can already open. See Fair use below.

### Why does Windows show a warning on first launch?

The Windows installer is not signed yet, so SmartScreen asks once. The Install section says what to click, and the download page lists the SHA-256 of every file so you can check yours. The macOS build is signed and notarized by Apple and opens without a warning.

### How do I update?

Updates arrive inside the app.

### Which OmniGet is the original?

This repository, tonhowtf/omniget, and getomniget.com. Forks are legal under GPL-3.0 and some use similar names; getomniget.com/forks tells them apart.

More answers are in the docs FAQ on the official website.

## Fair use

OmniGet downloads what your own session can already open. It does not bypass DRM, break paywalls or share credentials. It is meant for personal copies and content you have the right to keep; you are responsible for copyright and each platform's terms. Platform owners: see PLATFORM-OWNERS.md.

## License

GPL-3.0
