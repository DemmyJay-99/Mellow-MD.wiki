# Mellow-MD: How to Create a Plugin

A plugin is a single JavaScript file that exports one command object. Drop it in the `plugins/` folder, or install it from a Gist URL, and the bot loads it automatically (plugins are hot reloaded). This guide uses the `antidelete` plugin as the running example.

## 1. Quick start

1. Create a file in `plugins/`, e.g. `plugins/antidelete.js`.
2. `export default` an object with the fields in section 3. Plugin files must always export a default object.
3. Nothing to restart: plugins are hot reloaded. To install from a Gist instead, see section 5.
4. Send `.antidelete me` (use your own prefix) to test.

## 2. File structure

```js
export default {
  name: "hello",
  description: "Says hello.",
  category: "general",
  usage: "hello",
  aliases: ["hi"],
  ownerOnly: false,
  execute: async (sock, msg, args, mellow = {}) => {
    const { chatID } = mellow;
    return sock.sendMessage(chatID, { text: "Hello!" });
  },
};
```

That is a complete, working plugin.

## 3. Plugin fields

| Field | Type | Required | What it does |
| --- | --- | --- | --- |
| `name` | string | Yes | The main command word users type. Keep it lowercase, no spaces. |
| `description` | string | Yes | One-line summary shown in the menu/help. |
| `category` | string | Yes | Groups the command in the menu (e.g. `general`, `utility`, `downloaders`, `owner`, `group`, `bot`, `dev`, `media`, `sudo`, `vars`, `whatsapp`). |
| `usage` | string | Recommended | Shows how to call it. Convention: `<required>` and `[optional]`; `a\|b` for choices. |
| `aliases` | string\[\] | Optional | Alternate names that trigger the same command. Must not clash with other commands. |
| `ownerOnly` | boolean | Optional | If `true`, only the bot owner can run it. |
| `execute` | async function | Yes | The code that runs when the command is triggered. |

## 4. The `execute` function

```js
execute: async (sock, msg, args, mellow = {}) => { ... }
```

| Parameter | What it is |
| --- | --- |
| `sock` | The Baileys socket. Use it to send messages: `sock.sendMessage(jid, content)`. |
| `msg` | The raw incoming message object from Baileys. |
| `args` | Array of words after the command. For `.antidelete me`, `args` is `["me"]`. |
| `mellow` | Helper context from Mellow-MD (full list below). The example destructures `chatID` (the chat to reply to). |

### The `mellow` object

Destructure only what you need:

```js
const { chatID, senderID, fromMe } = mellow;
```

| Field | What it holds |
| --- | --- |
| `fromMe` | Whether the message was sent by the bot's own account |
| `quotedMessage` | The message being replied to, if any |
| `quotedMessageText` | Text of the quoted message |
| `chatID` | JID of the chat the command came from |
| `senderID` | JID of the sender |
| `botID` | JID of the bot |
| `chatIDisGroup` | Whether the chat is a group |
| `ctxInfo` | Message context info (quote and mention data) |
| `pushname` | Sender's WhatsApp display name |

Always `return` the `sendMessage` call or `await` it, so errors are not silently lost.

## 5. Sharing your plugin

Upload your plugin to GitHub Gists, then submit the Gist URL at https://mellow-md.zone.id. Once approved, your plugin will be displayed for others to use.
