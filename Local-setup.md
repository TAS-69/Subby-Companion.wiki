# Local setup

Install Node.js 24 or newer. In this folder, install the pinned dependencies with `npm ci`.

Register a confidential application at [Twitch’s developer console](https://dev.twitch.tv/console/apps). For a local installation, register `http://localhost:3030/oauth/callback` as its OAuth redirect URL. For a hosted installation, use your HTTPS service origin followed by `/oauth/callback`.

Copy `.env.example` to `.env`. Set `TWITCH_CLIENT_ID`, `TWITCH_CLIENT_SECRET`, and `SUBBY_ENCRYPTION_KEY`. Generate the encryption key once with:

```
node -e "console.log(require('node:crypto').randomBytes(32).toString('base64'))"
```

Keep this key and the `data` directory private. Back them up together. Losing the key prevents the service from reading its saved Twitch sign-ins.

Start with `node --env-file=.env src/main.js`. In Minecraft, first set **Advanced → Connection settings → Companion address** to the service address, then run `/subby connect`. Use `http://localhost:3030` only when Minecraft can reach Companion on the same computer.

Use Subby 1.1.1 for this stable release. The 1.1.0-beta.1 preview also supports protocol 1 pairing. Subby 1.0.0 uses direct Twitch authentication and does not contain the Companion client.

If **Continue with Twitch** stays on the pairing page, use **Click here if redirect doesn’t work** below it. **Show Twitch sign-in URL** reveals a copyable direct link. Use that link in the same browser; to switch browsers, open the original Minecraft pairing link there first.
