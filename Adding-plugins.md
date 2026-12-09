# Mellow-MD: How to Create a Plugin

A plugin is a single JavaScript file that exports one command object. The Zapo build loads local files from `plugins/` at startup and loads installed Gists from `plugins/eplugins/`.

The default `master` branch uses Baileys. [Baileys plugin guide](https://github.com/DemmyJay-99/Mellow-MD/wiki/Baileys-Adding-plugins)

## 1. Quick start

1. Create `plugins/hello.js` with the example below.
2. Restart the bot to load the file. For a PM2 deployment, run `yarn restart`.
3. Send `.hello` from the linked WhatsApp account. Use your own prefix if you changed it.

## 2. File structure

```js
export default {
  name: "hello",
  description: "Says hello.",
  category: "General",
  usage: "hello",
  aliases: ["hi"],
  ownerOnly: false,
  execute: async ({ client, chatID }) => {
    return client.sendMessage(chatID, { text: "Hello!" });
  },
};
```

## 3. Plugin fields

| Field | Type | Required | What it does |
| --- | --- | --- | --- |
| `name` | string | Yes | The main command word users type. Use a single lowercase word. |
| `description` | string | Recommended | One-line summary shown in the menu and help. |
| `category` | string | Recommended | Groups the command in the menu, for example `General`, `Group`, or `Media`. |
| `usage` | string | Recommended | Shows how to call the command. Use `<required>` for required arguments and `[optional]` for optional arguments. |
| `aliases` | `string[]` | Optional | Alternate command names. Use names that are unique across plugins. |
| `ownerOnly` | boolean | Optional | When set to `true`, the command is reserved for the linked bot account and sudo users. |
| `execute` | function | Yes | The function that runs when the command is triggered. It can be async. |

## 4. The `execute` function

The bot calls `execute` with one object. Destructure the fields your plugin uses. To port an existing plugin that reads `mellow`, destructure the object as `{ sock, msg, args, ...mellow }`. [Command dispatcher](https://github.com/DemmyJay-99/Mellow-MD/blob/zapo-port/lib/handlers.js)

| Field | What it holds |
| --- | --- |
| `client` | Mellow-MD's WhatsApp adapter for the session. Use `client.sendMessage(chatID, content)` to reply. |
| `sock` | Alternate name for the same adapter. |
| `msg` | The normalized incoming message, including `msg.key` and `msg.message`. |
| `args` | Words after the command. For `.hello world`, this is `["world"]`. |
| `chatID` | JID of the chat where the command was sent. |
| `senderID` | JID of the sender. |
| `botID` | Identifier of the linked bot account. |
| `chatIDisGroup` | Whether the chat is a group. |
| `fromMe` | Whether the linked bot account sent the message. |
| `msgID` | ID of the incoming message. |
| `quotedMessage` | Content of the message being replied to, when present. |
| `quotedMessageText` | Text or caption of the quoted message. |
| `quotedLink` | Matched URL from the quoted message, when available. |
| `ctxInfo` | Message context, including quote and mention data. |
| `pushname` | Sender's WhatsApp display name. |

In builds with the translation preview, `argumentText` holds the text after the command name with internal spaces and line breaks preserved. [Translation preview](https://github.com/DemmyJay-99/Mellow-MD/wiki/Commands#translation-preview)

Use `client.client` when you need the underlying Zapo `WaClient`. Return or await the `sendMessage` call so the command handler can report errors. [WhatsApp adapter](https://github.com/DemmyJay-99/Mellow-MD/blob/zapo-port/lib/adapters.js)

Use `client.messages` and `client.contacts` to access the session's message and contact stores. For example, `await client.messages.getById(id)` looks up a stored message by ID. [Sticker plugin example](https://github.com/DemmyJay-99/Mellow-MD/blob/zapo-port/plugins/sticker.js)

To send a video as a WhatsApp GIF, include `gifPlayback: true` in the video payload. [GIF conversion example](https://github.com/DemmyJay-99/Mellow-MD/blob/zapo-port/plugins/togif.js)

## 5. Sharing your plugin

Put the plugin in a GitHub Gist with one `.js` file. From the bot account, run `.plugin <gist-url>` to load it into the running bot. Use `.delplugin <command>` to uninstall it. [Commands](https://github.com/DemmyJay-99/Mellow-MD/wiki/Commands)

To share your plugin publicly, submit the Gist URL to the Mellow-MD site. Approved plugins appear in the public directory. [Mellow-MD](https://mellow-md.zone.id)
