# Mellow-MD: Configuration Guide

Mellow-MD reads `config.env` from the project directory. Copy `.env.example` to `config.env` and fill in the settings you use. [Zapo configuration example](https://github.com/DemmyJay-99/Mellow-MD/blob/zapo-port/.env.example)

## WhatsApp sessions

The Zapo build reads its session registry from `sessions.json`. On first start it creates a registry with a single session named `default`. To run another WhatsApp account in the same process, add a session to the registry and restart the bot.

```json
{
  "sessions": [{ "id": "default" }, { "id": "alt" }]
}
```

Session IDs must be unique and start with a letter or number. The remaining characters can be letters, numbers, dots, underscores, or hyphens. Pair each account by selecting its session in the dashboard. The bot keeps each session's WhatsApp credentials, messages, threads, and contact records in its own `.auth/<id>.sqlite` file. [Pairing instructions](https://github.com/DemmyJay-99/Mellow-MD/wiki/Installation#pair-whatsapp)

## Settings

### Pairing and storage

| Setting | What it does |
| --- | --- |
| `SESSIONS_FILE` | Path to the session registry. Defaults to `./sessions.json`. |
| `PAIR_HOST` | Bind address of the pairing dashboard. Defaults to `127.0.0.1`. |
| `PAIR_PORT` | Pairing dashboard port. Falls back to `PORT`, then `3000`. |
| `SETTINGS_DB` | SQLite database for bot settings. Defaults to `./data/settings.sqlite`. Settings such as sudo users and group rules are scoped to the session ID. |

### General

| Setting | What it does |
| --- | --- |
| `PREFIX` | Comma-separated list of command prefixes, for example `PREFIX="!,.,#"`. Defaults to `!` and `.`. The bot owner can also change prefixes from chat with `prefix`. |
| `TIMEZONE` | Timezone for timestamps and commands such as `time`, for example `Asia/Kolkata`. |
| `AUTO_UPDATE_BOT` | Set to `true` to pull updates at startup. The bot also attempts a pull every 24 hours. |
| `REACT_EMOJI` | The emoji the bot reacts with when processing a command. |
| `ALWAYS_ONLINE` | Controls the **Always online** indicator in the startup message. |
| `OWNER_NAME` | Owner name displayed in the startup message. |
| `STICKER_PACKNAME` | Sticker pack name and optional author, written as `pack name,author`. |
| `WARN_LIMIT` | How many warnings a user gets before removal. Defaults to `3`. |

### Status

| Setting | What it does |
| --- | --- |
| `STATUS_ONLY_VIEW` | Comma-separated contact JIDs eligible for automatic status actions. |
| `STATUS_EXCEPT_VIEW` | Comma-separated contact JIDs to skip. |
| `STATUS_DOWNLOAD_JID` | The JID that downloaded statuses are sent to. |

### Antidelete storage

Antidelete caches supported messages received while it is enabled for the session. Its cleanup removes entries and their media after the 48-hour cutoff. [Antidelete command](https://github.com/DemmyJay-99/Mellow-MD/wiki/Commands#messages-status-and-profile)

| Setting | What it does |
| --- | --- |
| `ANTIDELETE_DB` | SQLite database for cached messages. Defaults to `./data/antidelete.sqlite`. |
| `ANTIDELETE_MEDIA_DIR` | Directory for cached media. Defaults to `./tmp/antidelete`. |
| `ANTIDELETE_MAX_MEDIA_BYTES` | Maximum size of a media file to cache, in bytes. Defaults to `52428800` (50 MiB). |

### Bank details

| Setting | What it does |
| --- | --- |
| `BANK_NAME` | Bank name included in the account details the bot sends when a user runs the bank command. |
| `BANK_NUMBER` | Account number included in the account details the bot sends when a user runs the bank command. |
| `BANK_ACCOUNT_NAME` | Account holder name included in the account details the bot sends when a user runs the bank command. |

### Keys

| Setting | What it does |
| --- | --- |
| `GENIUS_API_KEY` | Your API key for the Genius lyrics API. Needed for the bot to fetch lyrics. |
| `GROQ_API_KEY` | Your Groq API key. Required for `transcribe` and the `translate` preview. [Translation preview](https://github.com/DemmyJay-99/Mellow-MD/wiki/Commands#translation-preview) |

### Developer

| Setting | What it does |
| --- | --- |
| `EXPLICIT_LOGS` | Set to `true` for more detailed logging. |

Session-scoped logs are labeled with the linked WhatsApp number. Before pairing, the label is the session ID.

## YouTube cookies

Cookies are optional. If YouTube blocks the bot's downloads, give the bot your YouTube cookies with the `ytcookie` command. There is no setting in `config.env` for this.

1. Open a private (incognito) window and log in to YouTube.
2. In the same tab, go to `https://www.youtube.com/robots.txt`. This stops YouTube from rotating the cookie while you export it.
3. Use a cookie-export extension, such as "Get cookies.txt LOCALLY", to export the cookies for youtube.com in Netscape format. Make sure the file is named `cookies.txt`.
4. Close the private window without logging out, so the session stays valid.
5. In WhatsApp, send `cookies.txt` to the bot as a document, then reply to that document with `ytcookie`.

**Important**

- Use a throwaway Google account, not your main one. The cookie gives full access to the account, and YouTube can flag accounts that are used for downloading.
- Keep the cookie private. If it leaks, log out of that session.

## Template

```dotenv
# Session, pairing, and storage overrides
# SESSIONS_FILE=./sessions.json
# PAIR_HOST=127.0.0.1
# PAIR_PORT=3000
# SETTINGS_DB=./data/settings.sqlite

# General
PREFIX=!,.
TIMEZONE=
AUTO_UPDATE_BOT=
REACT_EMOJI=
ALWAYS_ONLINE=
OWNER_NAME=
STICKER_PACKNAME=
WARN_LIMIT=

# Status
STATUS_ONLY_VIEW=
STATUS_EXCEPT_VIEW=
STATUS_DOWNLOAD_JID=

# Antidelete overrides
# ANTIDELETE_DB=./data/antidelete.sqlite
# ANTIDELETE_MEDIA_DIR=./tmp/antidelete
# ANTIDELETE_MAX_MEDIA_BYTES=52428800

# Bank details
BANK_NAME=
BANK_NUMBER=
BANK_ACCOUNT_NAME=

# API keys
GENIUS_API_KEY=
GROQ_API_KEY=

# Developer
EXPLICIT_LOGS=
```

## Baileys configuration

The Baileys build on `master` uses the hosted `SESSION_ID` in `config.env`. [Baileys configuration guide](https://github.com/DemmyJay-99/Mellow-MD/wiki/Baileys-Configuration)
