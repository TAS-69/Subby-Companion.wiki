# Troubleshooting

## Minecraft cannot connect

Change **Companion address** under `/subby` → **Advanced → Connection settings** before `/subby connect`. A remote Minecraft server cannot use your computer's localhost service. Check the public `/health` page and that the reverse proxy forwards WebSocket upgrades.

The maintainer's `https://subby.falix.org` is a test/development server with no assurances of reliability. Self-hosting is expected.

## Continue with Twitch does nothing

Use **Click here if redirect doesn't work** below the button. **Show Twitch sign-in URL** reveals a copyable direct link. Use it in the same browser so the sign-in session matches. To switch browsers, open the original Minecraft pairing link in the new browser first. Expired links require a new pairing code.

Check that the Twitch application's redirect URL exactly matches your `SUBBY_BASE_URL` followed by `/oauth/callback`.

## No such built-in module: node:sqlite

Select **Node.js 24**, redeploy and restart. Node.js 20 cannot run this service's built-in SQLite database. An experimental SQLite warning on Node 24 does not by itself mean startup failed.

## Test command is unknown

Deploy Companion 0.1.1 or newer and restart the process. Type `subby help` in the host console, not Twitch chat. Use `subby channels` to find a linked channel. [Console guide →](Console-commands)

## No subscriber reaches the book

Check that Minecraft is connected and the correct profile is selected. Run a marked console test first to isolate Companion-to-Minecraft delivery. A successful simulation does not test Twitch EventSub intake. For additional Twitch event types, reconnect after enabling their permissions in Minecraft.

## Saved sign-ins cannot be decrypted

Restore the original `SUBBY_ENCRYPTION_KEY` that belongs to the data directory. Keep both in the same backup. Generating a new key during deployment makes saved Twitch sign-ins unreadable.
