# Mellow-MD: Commands

Every command is a plugin file in the `plugins/` folder. The command name is the file name without `.js`. Type your configured prefix before the name, for example `ping` becomes `<prefix>ping`. In usage, `<value>` is something you fill in, and `a|b` means pick one.

## General

| Command | Info | Usage | Aliases |
| --- | --- | --- | --- |
| `help` | Get help for commands | `help` for a list of all commands, or `help <command>` for help with one command | none |
| `menu` | List all available commands | `menu` | none |
| `ping` | Replies with pong! | `ping` | `p`, `pong`, `latency` |
| `uptime` | Check the bot's uptime | `uptime` | none |
| `version` | Check the bot's current version | `version` | none |
| `time` | Check the current time | `time` | none |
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
| `mute` | Mute the group | `mute <time in minutes>` | `silence` |
| `unmute` | Unmute the group | `unmute` | none |
| `tag` | Tag all members | `tag all\|admins\|nonadmins`, or reply to a message with `tag` | none |
| `ginfo` | Get group info | `ginfo` | none |
| `invite` | Get group invite link | `invite` | none |
| `revoke` | Revoke group invite link | `revoke` | none |
| `leave` | Leave a group | `leave` | `exit`, `part`, `leavegroup`, `left` |
| `gcname` | Change the group name | `gcname <new name>` | none |
| `gcdesc` | Change the group description | `gcdesc <new description>` | none |
| `gclabel` | Set a label for a group | `gclabel <label>` | none |
| `gpp` | Set group profile picture | Reply to an image with `gpp` | none |
| `welcome` | Toggle welcome messages for new group members | `welcome <on\|off>` | none |
| `goodbye` | Toggle goodbye messages for leaving group members | `goodbye <on\|off>` | none |
| `antilink` | Enable or disable antilink | `antilink on\|off\|set <warn\|kick\|delete>` | `alink` |
| `warn` | Warn a user | `warn <@user>` | none |
| `getwarn` | Get the number of warnings a user has | `getwarn @user` | none |
| `warnreset` | Reset warn count for a group member | Reply to a member or mention them | `wr` |
| `enable` | Enable a command for a specific group | `enable <command>` | none |
| `disable` | Disable a command for a specific group | `disable <command>` | none |

## Downloaders

| Command | Info | Usage | Aliases |
| --- | --- | --- | --- |
| `fb` | Download Facebook videos | `fb <fb URL>`, or reply to a message with the URL | `fbdl`, `facebook`, `facebookdl` |
| `insta` | Download IG reels | `insta <Insta URL>`, or reply to a message with the URL | `ig`, `igdl` |
| `tiktok` | Download Tiktok videos | `tiktok <TikTok URL>`, or reply to a message with the URL | `tt`, `tiktokdl`, `tiktokdownload`, `ttdl` |
| `twitter` | Download Twitter videos | `twitter <url>`, or reply to a Twitter video URL with `twitter` | `tw`, `twitterdl`, `xdl`, `twdl`, `xitter` |
| `play` | Search and download a song from YouTube | `play <song name>` | none |
| `yta` | Download YouTube audio | `yta <url>`, or reply to a YouTube video link with `yta` | none |
| `ytv` | Download YouTube videos | `ytv <url>`, or reply to a YouTube video link with `ytv` | none |

## Media and stickers

| Command | Info | Usage | Aliases |
| --- | --- | --- | --- |
| `sticker` | Convert an image or video to a sticker | Reply to an image or video message with `sticker` | `s` |
| `take` | Change the sticker by updating its metadata | Reply to a sticker with `take` | none |
| `mp3` | Convert video to MP3 | Reply to a video or document message with `mp3` | none |
| `mp4` | Convert video to mp4 format | `mp4 <video>`, or reply to a video with `mp4` | none |
| `reverse` | Reverse video or audio | Reply to a video or audio with `reverse` | none |
| `vv` | Reveal a quoted view-once media | Reply to a view-once message with `vv`, or `vv me` to send it to yourself | none |
| `morse` | Convert text to morse code | `morse <text>` | none |
| `demorse` | Convert morse code to text | `demorse <morse code>` | none |

## Messages, status and profile

| Command | Info | Usage | Aliases |
| --- | --- | --- | --- |
| `delete` | Delete quoted message | Reply to a message with `delete` | `dlt` |
| `edit` | Edit quoted message | Reply to a message with `edit` | none |
| `antidelete` | Prevents message deletion and notifies the user | `antidelete <me\|jid\|off>` | `antidel`, `adel` |
| `autostatus` | Automatically reacts to status updates based on configuration | `autostatus dl on\|off`, `autostatus view on\|off`, `autostatus like on\|off`, or `autostatus` | `astatus`, `as` |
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
| `plugin` | Install external plugins | `plugin <url>`, or reply to a URL with `plugin` | `install` |
| `delplugin` | Uninstall external plugins | `delplugin <plugin name>` | `uninstall` |
| `ytcookie` | Set the YouTube cookie used for downloads | Reply to a document named `cookies.txt` with `ytcookie` | none |
| `update` | Update the bot | `update` to check for updates, `update now` to update immediately | none |
| `restart` | Restart the bot | `restart` | `reboot`, `reload`, `rs` |
