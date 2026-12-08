# Mellow-MD: Installation Guide

## Panel deployment

The quickest way to run the bot is on a hosting panel. No local setup is needed.

1. Go to [mellow-md.zone.id](https://mellow-md.zone.id).
2. Click **Session**, enter your number, and get your pairing code.
3. Pair your WhatsApp account with the code. The bot sends your session ID to your WhatsApp DM.
4. Go to **Deployments** and select **Panel**.
5. Scroll to the bottom and paste the session ID from your WhatsApp DM.
6. Click **Download script** to get an `index.js` file.
7. Upload `index.js` to your panel server and hit **Start**.

## Termux installation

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

## VPS deployment

Get your session ID first: go to [mellow-md.zone.id](https://mellow-md.zone.id/), click Session, and pair with your number.
On your VPS, run:

```
sudo bash <(curl -fsSL https://raw.githubusercontent.com/DemmyJay-99/Mellow-MD/master/lib/vps.sh)
```