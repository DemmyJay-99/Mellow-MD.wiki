# Mellow-MD: Configuration Guide

Mellow-MD is configured through a `config.env` file. This guide lists each setting and what it does.

## Editing config.env

On Termux, the setup script opens `config.env` in nano for you. Fill in your values, then save and exit (`Ctrl+O`, `Enter`, `Ctrl+X`).

## Settings

### Required

| Setting | What it does |
| --- | --- |
| `SESSION_ID` | Your session ID from [mellow-md.zone.id](https://mellow-md.zone.id). The bot needs it to link to your WhatsApp account. |

### General

| Setting | What it does |
| --- | --- |
| `PREFIX` | Comma-separated list of command prefixes, e.g. `!,.,#`. Commas themselves cannot be used as prefixes. |
| `TIMEZONE` | The bot's timezone, e.g. `Asia/Kolkata`. |
| `AUTO_UPDATE_BOT` | Whether the bot updates itself automatically. |
| `REACT_EMOJI` | The emoji the bot reacts with. |
| `ALWAYS_ONLINE` | Whether the bot shows as always online. |
| `STICKER_PACKNAME` | The pack name set on stickers the bot creates. |
| `WARN_LIMIT` | How many warnings a user gets before action is taken. |

### Status

| Setting | What it does |
| --- | --- |
| `STATUS_ONLY_VIEW` | Contacts whose statuses the bot views. |
| `STATUS_EXCEPT_VIEW` | Contacts whose statuses the bot skips. |
| `STATUS_DOWNLOAD_JID` | The JID that downloaded statuses are sent to. |

### Bank details

| Setting | What it does |
| --- | --- |
| `BANK_NAME` | Bank name included in the account details the bot sends when a user runs the bank command. |
| `BANK_NUMBER` | Account number included in the account details the bot sends when a user runs the bank command. |
| `BANK_ACCOUNT_NAME` | Account holder name included in the account details the bot sends when a user runs the bank command. |

### Keys and cookies

| Setting | What it does |
| --- | --- |
| `YT_COOKIE` | A Netscape-format cookie from youtube.com. It must be wrapped in double quotes. |
| `GENIUS_API_KEY` | Your API key for the Genius lyrics API. Needed for the bot to fetch lyrics. |

### Database

| Setting | What it does |
| --- | --- |
| `MONGO_URL` | Your MongoDB connection URL. If it is not set, the bot uses SQLite instead. |

### Developer

| Setting | What it does |
| --- | --- |
| `EXPLICIT_LOGS` | Turns on more detailed logging. |
| `MSG_MAX_AGE` | Maximum message age, in milliseconds. |

## Template

```dotenv
# NECESSARY
SESSION_ID =

# CONFIG

# Comma-separated list of prefixes.
# Example: !,.,#
# Note: commas themselves cannot be used as prefixes.
PREFIX =
BANK_NAME =
BANK_NUMBER =
BANK_ACCOUNT_NAME =
STATUS_ONLY_VIEW =
STATUS_EXCEPT_VIEW =
STATUS_DOWNLOAD_JID =
# TIMEZONE example: "Asia/Kolkata"
TIMEZONE =

AUTO_UPDATE_BOT =
REACT_EMOJI =
ALWAYS_ONLINE =
STICKER_PACKNAME =
WARN_LIMIT =

# MongoDB connection URL.
# Defaults to SQLite if undefined.
MONGO_URL =

# Netscape format cookie from youtube.com.
# Must be wrapped in double quotes.
YT_COOKIE =

# API KEYS
GENIUS_API_KEY =

# DEV
EXPLICIT_LOGS =
MSG_MAX_AGE = # in milliseconds
```
