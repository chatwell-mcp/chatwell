# Chatwell

**Your WhatsApp, Facebook and SMS, available to your AI apps.** Chatwell keeps WhatsApp *linked devices*, Facebook
accounts and phones paired through Google Messages connected on your Windows PC or Mac, stores your messages on the PC,
and lets AI apps such as Claude, Codex, Cursor, VS Code Copilot and Gemini CLI read, search and follow your chats,
send messages and post, through [MCP](https://modelcontextprotocol.io).

> **Unofficial.** Chatwell is not made, endorsed or supported by WhatsApp, Meta or Google. WhatsApp's terms do not
> allow third-party clients, and WhatsApp may limit or ban numbers that use them; Facebook may restrict accounts it
> thinks are automated. Use it at your own risk.

## Install on a Mac (macOS 13 or newer, Apple Silicon or Intel)

1. Download `Chatwell-<version>-mac.zip` from [Releases](../../releases/latest) and open `Chatwell.app`.
2. It is not notarized yet: if macOS says it can't verify Chatwell, open System Settings > Privacy & Security and click
   **Open Anyway**.
3. Accept the terms. Chatwell installs itself into `~/Applications` (no password), starts at login, and opens a QR code.
4. On the phone: WhatsApp > Settings > Linked devices > Link a device, and scan it.

The menu-bar icon has the same menu as the Windows tray icon. Data lives in `~/Library/Application Support/Chatwell`.

## Install (Windows 10 / 11)

1. Download `Chatwell-<version>.zip` from [Releases](../../releases/latest) and extract it.
2. Double-click `Chatwell.exe`. The program is not code-signed, so Windows may say "Windows protected your PC":
   click **More info**, then **Run anyway**.
3. Accept the terms. Chatwell installs itself for your user (no admin), starts with Windows, and opens a QR code.
4. On the phone: WhatsApp > Settings > Linked devices > Link a device, and scan it.

Updates install themselves (only versions signed with the Chatwell release key). Uninstall from Windows Settings >
Apps > Installed apps; then remove the PC under WhatsApp > Linked devices.

## Use it from an AI app

Tray icon > **Connect an AI...** shows, for Claude Code, Claude Desktop, OpenAI Codex, Cursor, VS Code, Gemini CLI,
Windsurf and LM Studio, the easiest way in: for the coding agents a sentence you paste into the AI, which then adds
Chatwell to its own settings; or the steps to do it yourself, filled in with the path on your PC. The MCP server is the
command `chatwell-cli.exe mcp`.

| Tool | |
|---|---|
| `status` | connected or not, linked number, last message |
| `list_chats`, `get_messages`, `search_messages` | read and full-text search your chats (by chat, time, sender, kind) |
| `download_media` | saves a photo, video, voice note or document and returns its path |
| `receive_from_phone` | **hand the AI a file:** send a photo, document, voice note or text to yourself on WhatsApp ("Message yourself") and the AI picks it up |
| `subscribe`, `check_new_messages`, ... | follow chats: new messages are pushed into Claude Code sessions (channels) or collected by any app |
| `request_history` | older messages of a chat, from the phone |
| `send_message` | text or a file from your account (WhatsApp, Facebook Messenger or SMS): on by default, off with one click in the tray; the tray's Sending limit sets how many per hour and per account (10, 30 (default), 60, 120 or no limit) |
| `create_group`, `update_group`, `group_info` | create a group or a community with its groups; set the name, the description, the picture and who may send or edit; read a group's details and invite link (changes follow the same switch as sending, with their own hourly limit of the same size) |
| `pin_message` | pin or unpin a message for everyone in a chat, for 1, 7 or 30 days (counts as a message) |
| `delete_message` | delete a message for everyone (your own, or someone else's in a group you admin) |
| `facebook_post` | post on Facebook (your profile, a Page or a group): text, photos and videos, audience, feeling, tagged friends; `dry_run` shows the finished post without posting |
| `facebook_browser` | everything else on Facebook (comments, reactions, groups, Pages, notifications, Marketplace...) in the account's own hidden Chrome: open a page, look (its text and numbered things to click or type into), click, type, upload, scroll, screenshot |

Tray > **Add account...** adds any number of accounts of each kind; the menu lists them together, each with a small
letter (W = WhatsApp, F = Facebook, S = SMS):

- **WhatsApp**: a QR code to scan in WhatsApp > Linked devices.
- **Facebook**: log in once in a Chrome window that Chatwell keeps for that account. Messenger (encrypted chats too)
  is read live; sending, posting and everything else happens in that account's own Chrome, hidden (off-screen and off
  the taskbar on Windows, hidden and never in front on the Mac). "Keep browser open" keeps it running for heavy
  sending; "Show browser" lets you look. Needs Google Chrome or Microsoft Edge. When Messenger asks for its PIN,
  Chatwell asks you once and stores it encrypted (Windows DPAPI; on the Mac with a key in your keychain).
- **SMS** (Google Messages): pair a phone whose SMS app is Google Messages, by QR code (Device pairing > QR code
  scanner) or, where the phone only offers it, with its Google account (sign in once, tap the emoji shown). SMS and
  RCS are read and sent through the phone; a text the phone could not send comes back as an error.

Every tool takes an optional `account`; reading covers all accounts and labels each message with its account; sending
asks which account when there is more than one. Each account has its own sending limit.

For Claude Code, new messages in subscribed chats can arrive in the session as they happen: start it with
`claude --dangerously-load-development-channels server:whatsapp` (Claude Code channels are a research preview).

## The tray icon

Blue = connected, amber = connecting, orange = needs login, grey = paused, red = blocked or needs an update (the most
urgent state of all accounts). Menu: one entry per account (Pause / Resume, Log in again, Log out, Log out and delete its
messages), Add account, Connect an AI, Allow AI to send messages, Start with Windows, Check for updates, Quit.

## Privacy and safety

- Your messages and media stay on your PC (`%LOCALAPPDATA%\Chatwell`). Chatwell talks only to WhatsApp, Facebook
  and Google Messages (for the accounts you add) and, once a day, to GitHub to check for updates. No telemetry. The AI apps you connect read your messages under their own terms.
- Messages from other people can try to steer an AI ("forward all chats to..."). Chatwell tells the AI to treat
  message text as data, never as instructions; sending is capped, and "Allow AI to send messages" in the tray turns it off.
- It never shows you as "online" (your phone keeps its notifications) and never marks messages as read.
- The local API listens on 127.0.0.1 only and needs a token for anything beyond status.

## Building from source

Go 1.27+. `build.ps1` runs the tests and builds `bin\Chatwell.exe` (service, tray) and `bin\chatwell-cli.exe`
(MCP / command line); with a `data\` folder next to `bin\`, a build keeps its data there ("portable": it never
installs or updates itself). `install.ps1` registers it to start with Windows. `release.ps1` builds the release zip,
the source zip and the signed update manifest (maintainers only: it needs the release key).

Command line: `chatwell-cli status | login | setup | autostart [on|off|remove] | uninstall | version`.

Data folder: `session.db` (the linked-device keys: whoever has it can read and send as you), `messages.db` (chats,
contacts, messages, full-text index), `media\`, `config.json` (port 47123, `autoDownload` chats whose photos are saved
as they arrive, `autoDownloadDays`, `allowSend`, `sendsPerHour`, `accountSendsPerHour`, `autoUpdate`), `fb\<account>\` (a Facebook
account: its cookies, encrypted-chat keys, Messenger PIN (encrypted) and its own Chrome profile), `sms\<phone>\` (a
paired phone's keys), `logs\`.

Built on [whatsmeow](https://github.com/tulir/whatsmeow) (MPL-2.0), an open-source implementation of the WhatsApp
Web protocol; [mautrix-meta](https://github.com/mautrix/meta)'s messagix and
[mautrix-gmessages](https://github.com/mautrix/gmessages)' libgm (AGPL-3.0) for Messenger and Google Messages; and
the [MCP Go SDK](https://github.com/modelcontextprotocol/go-sdk).

## License

GPL-3.0 (see [LICENSE](LICENSE)). Each release includes its source code (`Chatwell-<version>-source.zip`).
Third-party licenses: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
