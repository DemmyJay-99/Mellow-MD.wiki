# Mellow-MD: Commands

This reference covers the Zapo build on `zapo-port`. A command's main name is defined by the plugin's `name` field. Type your configured prefix before the name, for example `.ping`. In usage, angle brackets mark values you supply, square brackets mark optional arguments, and a pipe separates choices. [Plugin source](https://github.com/DemmyJay-99/Mellow-MD/tree/zapo-port/plugins)

The linked bot account and its sudo users can run owner commands. In a group, pass one or more command names or aliases to `enable` or `disable` to change access for members. For example, `.enable ping s` enables `ping` and `sticker`. Send either command without arguments to list the commands enabled for group members.

The default `master` branch uses Baileys. [Baileys command reference](https://github.com/DemmyJay-99/Mellow-MD/wiki/Baileys-Commands)

## General

| Command | Info | Usage | Aliases |
| --- | --- | --- | --- |
| `help` | Get help for commands | `help` for a list of all commands, or `help <command>` for help with one command | none |
| `menu` | List all available commands | `menu` | none |
| `ping` | Replies with pong! | `ping` | `p`, `pong`, `latency` |
| `uptime` | Check the bot's uptime | `uptime` | none |
| `version` | Check the bot's current version | `version` | none |
| `time` | Check the current time | `time [timezone]` | none |
| `repo` | Get the repository link of the bot | `repo` | none |
| `qr` | Generate QR code | `qr <text>` | none |
| `jid` | Get the JID of a user | `jid` | none |
| `lid` | Get the LID of a user | `lid` | none |
| `lyrics` | Get song lyrics | Reply to a song name with `lyrics`, or use `lyrics <song name>` | none |
| `aza` | Send bank account details | `aza` | `bank`, `bankinfo`, `bankdetails` |

## Group management

| Command | Info | Usage | Aliases |
| --- | --- | --- | --- |
| `add` | Add a user to the group | `add <number>` | none |
| `kick` | Remove a user from the group | Reply to a user or mention them | `remove`, `kickuser`, `removeuser`, `k` |
| `promote` | Promote a user to admin | Reply to a user or mention them | `promoteuser`, `makeadmin`, `prom` |
| `demote` | Demote a user | Reply to a user or mention them | none |
| `mute` | Restrict group posting to admins | `mute [minutes]` | `silence` |
| `unmute` | Unmute the group | `unmute` | none |
| `tag` | Tag all members | `tag all\|admins\|nonadmins`, or reply to a message with `tag` | none |
| `ginfo` | Get group info | `ginfo` | none |
| `invite` | Get group invite link | `invite` | none |
| `revoke` | Revoke group invite link | `revoke` | none |
| `leave` | Leave a group | `leave` | `exit`, `part`, `leavegroup`, `left` |
| `gcname` | Change the group name | `gcname <new name>` | none |
| `gcdesc` | Change the group description | `gcdesc <new description>` | none |
| `gclabel` | Set the bot's member label in a group | `gclabel <label>` | none |
| `gpp` | Set group profile picture | Reply to an image with `gpp` | none |
| `setwallpaper` | Set or clear the group wallpaper | Reply to an image with `setwallpaper`, or use `setwallpaper <image URL>` or `setwallpaper clear`. Send `setwallpaper` for stock and solid options. | `wallpaper`, `chatwallpaper`, `settheme` |
| `welcome` | Toggle welcome messages for new group members | `welcome [on\|off]` | none |
| `goodbye` | Toggle goodbye messages for leaving group members | `goodbye [on\|off]` | none |
| `antilink` | Configure moderation of links in group messages | `antilink [on\|off\|set <warn\|kick\|delete>]` | `alink` |
| `antigstatus` | Moderate WhatsApp status posts that mention the group | `antigstatus [on\|off\|set <warn\|kick\|delete>]` | `agstatus` |
| `warn` | Warn a user | `warn <@user>` | none |
| `getwarn` | Get the number of warnings a user has | `getwarn @user` | none |
| `warnreset` | Reset warn count for a group member | Reply to a member or mention them | `wr` |
| `enable` | Enable commands for group members | `enable [command ...]` | none |
| `disable` | Disable commands for group members | `disable [command ...]` | none |

Send `welcome`, `goodbye`, `antilink`, or `antigstatus` without arguments to see its current settings.

## Downloaders

| Command | Info | Usage | Aliases |
| --- | --- | --- | --- |
| `fb` | Download Facebook videos | `fb <fb URL>`, or reply to a message with the URL | `fbdl`, `facebook`, `facebookdl` |
| `insta` | Download IG reels | `insta <Insta URL>`, or reply to a message with the URL | `ig`, `igdl` |
| `tiktok` | Download Tiktok videos | `tiktok <TikTok URL>`, or reply to a message with the URL | `tt`, `tiktokdl`, `tiktokdownload`, `ttdl` |
| `tiktok2` | Download a TikTok video using the alternate downloader | `tiktok2 <TikTok URL>`, or reply to the URL with `tiktok2` | `tt2`, `ttdl2`, `tiktokdl2` |
| `twitter` | Download Twitter videos | `twitter <url>`, or reply to a Twitter video URL with `twitter` | `tw`, `twitterdl`, `xdl`, `twdl`, `xitter` |
| `play` | Search and download a song from YouTube | `play <song name>` | none |
| `yta` | Download YouTube audio | `yta <url>`, or reply to a YouTube video link with `yta` | none |
| `ytv` | Download YouTube videos | `ytv <url>`, or reply to a YouTube video link with `ytv` | none |
| `gif` | Search for and send GIFs | `gif <search term> [count]` | none |

## Media and stickers

| Command | Info | Usage | Aliases |
| --- | --- | --- | --- |
| `sticker` | Convert an image, video, or text message to a sticker | Reply to the message with `sticker` | `s` |
| `asticker` | Make an audio sticker | Reply to a video with `asticker`, or reply to audio with `asticker` and then reply to a sticker with `asticker` to attach it. | `astick`, `astik` |
| `take` | Change the sticker by updating its metadata | Reply to a sticker with `take` | none |
| `toimg` | Convert a sticker to PNG | Reply to a sticker with `toimg`. For an animated sticker, this returns its first frame. | none |
| `topdf` | Convert an image to a single-page A4 PDF | Reply to a photo or an image sent as a document with `topdf` | none |
| `mp3` | Convert audio or video to MP3 | Reply to an audio, video, or media document message with `mp3` | none |
| `mp4` | Convert a video or animated sticker to MP4 | Reply to a video, video file, or animated sticker with `mp4` | none |
| `togif` | Send a video or animated sticker as a WhatsApp GIF | Reply to a video, video note, video file, or animated sticker with `togif` | none |
| `frame` | Extract a video frame as a PNG image | Reply to a video, video note, or video file with `frame [seconds]`. Time defaults to `0` and can be fractional, for example `0.5`. | none |
| `vnote` | Convert audio or video into a voice note | Reply to an audio, video, or media document message with `vnote` | none |
| `transcribe` | Transcribe an audio message using Groq | Reply to an audio message with `transcribe`. Requires `GROQ_API_KEY`. | `ts` |
| `reverse` | Reverse video or audio | Reply to a video or audio with `reverse` | none |
| `vv` | Reveal a quoted view-once media | Reply to a view-once message with `vv`, or `vv me` to send it to yourself | none |
| `morse` | Convert text to morse code | `morse <text>` | none |
| `demorse` | Convert morse code to text | `demorse <morse code>` | none |

## Translation preview

The `translate` command sends typed or quoted text to Groq, which detects the source language and translates it. Set `GROQ_API_KEY` in `config.env` on a Zapo build that includes the preview. [API key settings](https://github.com/DemmyJay-99/Mellow-MD/wiki/Configuration#keys)

- Send `.translate fr Hello` to translate `Hello` into French.
- Reply to a message with `.translate es` to translate it into Spanish.
- Reply with `.translate` to translate the message into English.

Language codes are case-insensitive. The preview lists supported codes in `translate-languages.txt`.

## Messages, status and profile

| Command | Info | Usage | Aliases |
| --- | --- | --- | --- |
| `delete` | Delete quoted message | Reply to a message with `delete` | `dlt` |
| `edit` | Edit a quoted message sent by the bot account | Reply to the message with `edit <new text>` | none |
| `pin` | Pin a quoted message | Reply with `pin [days]`. Choose `1`, `7`, or `30` days. The default is `1`. | none |
| `unpin` | Unpin a quoted message | Reply to the message with `unpin` | none |
| `antidelete` | Forward cached copies of deleted messages | `antidelete me`, `antidelete <jid>`, `antidelete off`, or `antidelete` to view its current setting | `antidel`, `adel` |
| `autostatus` | Configure automatic viewing, reactions, or downloads for statuses | `autostatus on\|off`, `autostatus <view\|like\|dl> <on\|off>`, or `autostatus` to view settings | `astatus`, `as` |
| `addpp` | Add profile picture | Reply to an image with `addpp` | none |
| `rmpp` | Remove profile picture | `rmpp` | none |
| `block` | Block a user on WhatsApp | Reply to a user, mention them, or use `block <number>` | none |
| `unblock` | Unblock a user on WhatsApp | Reply to a user, mention them, or use `unblock <number>` | none |

## Owner and sudo

| Command | Info | Usage | Aliases |
| --- | --- | --- | --- |
| `setsudo` | Add sudo user | Reply to a user or mention one, or use `setsudo <number>` | `addsudo`, `sudoadd`, `addsudouser`, `asudo` |
| `delsudo` | Remove a user from sudo | Reply to a user or mention one | `removesudo`, `unsudo`, `dsudo` |
| `getsudo` | Get sudo users | `getsudo` | none |
| `setvar` | Set environment variables | `setvar <variable>=<value>` | `addvar`, `updatevar`, `setenv`, `avar` |
| `getvar` | Get environment variables | `getvar <variable>` | none |
| `delvar` | Delete environment variables | `delvar <variable>` | `deletevar`, `removevar`, `unsetvar`, `dvar` |
| `allvars` | Get all environment variables | `allvars` | none |
| `prefix` | Update the command prefix | `prefix <new prefix>` | none |
| `plugin` | Install an external plugin from a GitHub Gist | `plugin <gist-url>`, or reply to the URL with `plugin` | `install` |
| `delplugin` | Uninstall external plugins | `delplugin <plugin name>` | `uninstall` |
| `ytcookie` | Set the YouTube cookie used for downloads | Reply to a document named `cookies.txt` with `ytcookie` | none |
| `update` | Update the bot | `update` to check for updates, `update now` to update immediately | none |
| `restart` | Restart the bot | `restart` | `reboot`, `reload`, `rs` |
