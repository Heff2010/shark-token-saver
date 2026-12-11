# Shark Token Saver (for shark2mqtt)

A small Firefox extension that lets you do the SharkNinja login yourself, in your normal browser, and saves the `shark2mqtt_tokens.json` token file that [shark2mqtt](https://github.com/CamSoper/shark2mqtt) uses.

Use it when shark2mqtt's automatic login fails with Cloudflare's "verify you are human" check (for example *"We couldn't load the security challenge"*), or when you'd rather not let an automated browser log in to your Shark account at all. Because you're a real person in a real browser, the check passes. With the token file in place, shark2mqtt uses the saved token and skips its own browser login.

It works with:

- [shark2mqtt](https://github.com/CamSoper/shark2mqtt) run in Docker (any version that loads `shark2mqtt_tokens.json` from its token folder; v1.7.0 and later can also turn the automated login off with `BROWSER_LOGIN=false`).
- The Shark2MQTT Home Assistant app ([400HPMustang/shark2mqtt-addon](https://github.com/400HPMustang/shark2mqtt-addon)).
- The Claude Shark2MQTT Home Assistant app ([Heff2010/shark2mqtt-addon-claude_fork](https://github.com/Heff2010/shark2mqtt-addon-claude_fork)), which has a **Shark token** option you can paste into.

> [!NOTE]
> **Claude Shark2MQTT is a personal test build.** It's where fixes for one robot (a UR2850ZEUS) are tried out before they're offered to the original projects. It runs its own copy of the bridge, which can lag behind the original's releases. If you install it just for the paste-in **Shark token** option, you're also signing up for that test build and its slower updates. For most people, the original app with the token file copied in (below) is the better choice.

The login settings (client ID, redirect address, scopes and token format) are copied exactly from shark2mqtt's own code, and a test checks them against it.

## Install (one-time, temporary)

1. Download this repository (green **Code** button, then **Download ZIP**) and unzip it somewhere.
2. In Firefox, open `about:debugging#/runtime/this-firefox`.
3. Click **Load Temporary Add-on…** and choose `manifest.json` in the unzipped folder.

The extension stays loaded until you close Firefox, which is all you need for one login.

## Get a token

1. Click the puzzle-piece (Extensions) button in the toolbar, then **Shark Token Saver**.
2. Pick your region (US or EU) and click **Start Shark login**.
3. Sign in on the SharkNinja page that opens: email, the "verify you are human" box, then password. If it offers to set up a passkey, skip it.
4. When the login finishes, the tab switches to a result page and Firefox asks where to save `shark2mqtt_tokens.json`. The page also has a **Copy token** button.

If Firefox briefly asks which app should open a `com.sharkninja.shark` link, cancel it. The extension has already captured what it needs.

Use a **fresh login for each install** of shark2mqtt. Don't copy one install's token file into another, because the two would then share a refresh token that Shark may rotate.

## Use the token with shark2mqtt (Docker)

shark2mqtt looks for `shark2mqtt_tokens.json` in its token folder, set by `TOKEN_DIR` (default `/data`, the container's data volume).

1. Stop the container.
2. Copy `shark2mqtt_tokens.json` into the folder you mount as `/data` (or your `TOKEN_DIR`).
3. Optional, v1.7.0 and later: set `BROWSER_LOGIN=false` so shark2mqtt never tries the automated login. When the token stops working it logs "Shark login needed" and waits for a new token file instead of retrying.
4. Start the container. The log should say `Loaded cached tokens from /data/shark2mqtt_tokens.json`.

The refresh token is long-lived, so you normally only need to do this again if SharkNinja ends the session (for example after a password change).

## Use the token with a Home Assistant app

### If the app has a Shark token option (Claude Shark2MQTT)

Click **Copy token** on the result page, paste it into the app's **Shark token** option, save, and start the app.

This is the easiest way in, but remember Claude Shark2MQTT is a test build that may lag behind on updates (see the note at the top).

### Otherwise: copy the file into the app's data folder (HA OS)

HA now calls add-ons **apps**, and their data lives under `/mnt/data/supervisor/apps/data/` on the host (older installs used `addons/data`).

1. Put `shark2mqtt_tokens.json` in HA's `share` folder, for example with the Samba app (`\\homeassistant.local\share`).
2. Open the HA OS console (VM console or a keyboard on the machine). At the `ha >` prompt, type `login`.
3. Find the app's data folder and copy the file in. `<slug>` is `shark2mqtt` for the original app:
   ```
   find / -type d -name "*_<slug>" 2>/dev/null
   cp /mnt/data/supervisor/share/shark2mqtt_tokens.json /mnt/data/supervisor/apps/data/<hash>_<slug>/
   ls -l /mnt/data/supervisor/apps/data/<hash>_<slug>/
   ```
   Some VM consoles (such as Unraid's noVNC) can't paste into a text console. Shell wildcards save typing, for example `/mnt/d*/su*/apps/data/<first letters of hash>*/`.
4. Delete the share copy with `rm /mnt/data/supervisor/share/shark2mqtt_tokens.json`, then type `exit`.
5. Start the app. Its log should say `Loaded cached tokens from /data/shark2mqtt_tokens.json`.

## Clean up

The token works like a password for your Shark account.

- On the result page, click **Clear from this browser**, and delete any saved copy of the file once shark2mqtt has it.
- Make sure no copy is left in HA's `share` folder or anywhere else shared.

## Troubleshooting

- **"Shark refused the token exchange":** the one-time code expired or was already used. Click **Start Shark login** again.
- **"Your account has been locked":** stop and wait a few hours. Repeated tries make it worse.
- **The result page never appears:** make sure you clicked **Start Shark login** in the extension, rather than opening the Shark site on your own. The extension only accepts logins it started.

## What it does and doesn't do

- It only has access to `login.sharkninja.com` and `logineu.sharkninja.com`.
- It never reads what you type, and it doesn't inject anything into web pages. It only reads the final redirect that carries the one-time login code.
- Your token is sent only to SharkNinja's own token endpoint. The result is kept in the extension's local storage until you click **Clear**.

## Development

- `shared.js`: constants copied from shark2mqtt's `src/const.py` (`REGIONS`, `AUTH0_SCOPES`) and the token-file shape (`TokenData` in `src/shark_auth.py`). If shark2mqtt changes those, update this file.
- `background.js`: starts the login (PKCE), catches the `com.sharkninja.shark://` redirect, exchanges the code and saves the file.
- Tests (Node 18+):
  - `node tests/flow.test.js` runs `background.js` against a fake Firefox API and a fake Shark server: happy path, duplicate redirects, state mismatch, Auth0 error redirect, refused exchange, and stray redirects.
  - `SHARK2MQTT_SRC=/path/to/shark2mqtt node tests/parity.test.js` compares the PKCE challenge, the authorize URL (both regions) and the token file against shark2mqtt's own Python, by loading the file through `SharkAuth`. Needs `python3` with shark2mqtt's requirements installed. CI runs it against the latest [CamSoper/shark2mqtt](https://github.com/CamSoper/shark2mqtt).
- Lint: `npx web-ext lint --source-dir .`
- Ideas: a Chrome (MV3) version, and a capture-only mode for an in-Home-Assistant login panel.

## Credits and attribution

This extension is based on the design of **OnStar Auth Token Saver** by Matt Nelson ([metheos](https://github.com/metheos)): https://github.com/metheos/onstar_firefox

Its overall structure, the way it catches the login's final redirect to the phone app's custom address, its PKCE login handling and its token-file download approach all follow that project. This project added the SharkNinja login, the shark2mqtt token file format, the result page, the Home Assistant steps and the tests.

**License note:** the original OnStar Auth Token Saver repository has no license. The parts of this extension derived from it remain the work of their original author and are credited to that author. Nothing in this repository relicenses them; any license here covers only the changes and additions made here. They are included in good faith, with credit, and will be removed if the original author asks. Original authors can request removal by opening an issue on this repository.

The Shark login constants and token file format come from **shark2mqtt** by Cam Soper ([CamSoper](https://github.com/CamSoper)), MIT licensed: https://github.com/CamSoper/shark2mqtt

This extension isn't made by or affiliated with SharkNinja.

The extension was first developed in [Heff2010/shark2mqtt-addon-claude_fork](https://github.com/Heff2010/shark2mqtt-addon-claude_fork) under `tools/firefox-token-saver/`, and moved here with its history.
