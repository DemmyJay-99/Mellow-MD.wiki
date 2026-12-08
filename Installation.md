# Mellow-MD: Installation Guide

## Zapo installation

Install Node.js 22 or later, Yarn Classic (1.x), Git, `curl`, and FFmpeg on the machine that will host the bot.

```bash
git clone --branch zapo-port https://github.com/DemmyJay-99/Mellow-MD.git
cd Mellow-MD
yarn install --frozen-lockfile
cp .env.example config.env
node index.js
```

In PowerShell, use `Copy-Item .env.example config.env` for the copy step. For PM2-managed startup, use `yarn start`. [Configuration](https://github.com/DemmyJay-99/Mellow-MD/wiki/Configuration)

### Pair WhatsApp

1. Open the pairing dashboard URL printed in the bot's logs. It defaults to `http://127.0.0.1:3000`.
2. In the `default` session, enter your WhatsApp number with the country code and select **Pair session**.
3. On your phone, open WhatsApp and go to **Linked devices**, then **Link a device** and **Link with phone number instead**. Enter the code from the dashboard.
4. When the dashboard shows the session as connected, send `.ping` from the linked WhatsApp account to check that the bot responds.

### Pair on a VPS

Forward the dashboard's loopback port over SSH. Run this on your own computer, using your VPS login in place of `user@your-vps`.

```bash
ssh -L 3000:127.0.0.1:3000 user@your-vps
```

Open `http://127.0.0.1:3000` on your computer while the tunnel is open. If you set `PAIR_PORT`, use that value as the destination port.

### Move an existing installation to Zapo

Start with a fresh `zapo-port` checkout, carry over the `config.env` settings you use, and link the WhatsApp account again through the dashboard. Zapo stores credentials per session in `.auth/<id>.sqlite`. Keep `.auth/`, the session registry, and the settings database on persistent storage to retain them across redeployments. [Session and storage settings](https://github.com/DemmyJay-99/Mellow-MD/wiki/Configuration#whatsapp-sessions)

## Baileys deployments

The steps below use the Baileys build on `master` and its hosted session ID.

### Panel deployment

The quickest way to run the bot is on a hosting panel. No local setup is needed.

1. Go to [mellow-md.zone.id](https://mellow-md.zone.id).
2. Click **Session**, enter your number, and get your pairing code.
3. Pair your WhatsApp account with the code. The bot sends your session ID to your WhatsApp DM.
4. Go to **Deployments** and select **Panel**.
5. Scroll to the bottom and paste the session ID from your WhatsApp DM.
6. Click **Download script** to get an `index.js` file.
7. Upload `index.js` to your panel server and hit **Start**.

### Termux installation

Installing on Termux takes two commands. Get your session ID first: go to [mellow-md.zone.id](https://mellow-md.zone.id), click **Session**, and pair with your number.

**Step 1.** In Termux, run:

```
bash <(curl -fsSL https://raw.githubusercontent.com/DemmyJay-99/Mellow-MD/master/lib/termux/install.sh)
```

This script sets up Ubuntu through proot-distro and logs you in to it.

**Step 2.** Once you are logged in to Ubuntu, run:

```
bash <(curl -fsSL https://raw.githubusercontent.com/DemmyJay-99/Mellow-MD/master/lib/termux/setup.sh)
```

This script opens `config.env` in nano. Paste your session ID into the file, then save and exit (`Ctrl+O`, `Enter`, `Ctrl+X`).

### VPS deployment

Get your session ID first: go to [mellow-md.zone.id](https://mellow-md.zone.id/), click Session, and pair with your number.
On your VPS, run:

```
curl -fsSL https://raw.githubusercontent.com/DemmyJay-99/Mellow-MD/master/lib/vps.sh -o mellow-vps.sh
bash mellow-vps.sh
```
