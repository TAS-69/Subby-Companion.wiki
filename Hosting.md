# Host Companion

Self-hosting is expected. One service can connect multiple independently authorized Twitch channels. It shares the application registration and delivery service; optional chat still speaks as each broadcaster, not a dedicated bot account.

## Choose your deployment

| Deployment | Start here |
| --- | --- |
| Ready-to-deploy runtime | [hosting branch README](https://github.com/TAS-69/Subby-Companion/tree/hosting) |
| Full main checkout | Install with `npm ci --omit=dev`, configure `.env`, then `npm run start:hosted` |
| Local development | [Local setup](Local-setup) |

Public hosting has been tested only on [falixnodes.net](https://falixnodes.net). **Falix is not a sponsor.** The runtime is not tied to a particular domain, but other hosts have not been verified.

## Configure your own host

Use Node.js 24. Create a confidential application at [Twitch's developer console](https://dev.twitch.tv/console/apps). Set its redirect URL to your public HTTPS origin followed by `/oauth/callback`.

Copy `.env.example` to a private `.env`. Set `SUBBY_BASE_URL` to **your own public HTTPS origin** before setup. Fill in `TWITCH_CLIENT_ID`, `TWITCH_CLIENT_SECRET` and a persistent `SUBBY_ENCRYPTION_KEY`. Set `SUBBY_DATA_DIR` to persistent storage (`./data` by default).

Generate the encryption key once:

```text
node -e "console.log(require('node:crypto').randomBytes(32).toString('base64'))"
```

Put an HTTPS reverse proxy in front of Companion and forward WebSocket upgrades. The hosted launcher binds `0.0.0.0` and uses `SERVER_PORT`, then `SUBBY_PORT`, then `3030`. The source checkout and hosting branch use the same launcher and service code.

Keep `.env`, data, keys and backups private. Preserve the key and data together across deployments. Each Minecraft installation has its own credential and connects outward; no extra Minecraft port needs to be opened.

The optional Dockerfile and Compose recipe start `src/main.js` directly with environment settings. Compose exposes its port only on localhost for a reverse proxy. The container recipe has not been executed in the release checks.

## Connect Minecraft

Check `https://YOUR-HOST/health` returns `{"status":"ok","protocol":1}`. In Minecraft, open `/subby` → **Advanced → Connection settings → Companion address** and **change the host before pairing**. Then run `/subby connect`, sign in with Twitch and confirm the channel.

> The maintainer's [https://subby.falix.org](https://subby.falix.org) is a **test/development server** with **no assurances of reliability**. **Self-hosting is expected.** It is not a production service and is not the base URL for your own deployment.

The default `localhost` URL works only if Minecraft can reach Companion on the same computer. Use your public HTTPS service URL for a remote server.

## Updates and checks

The `hosting` branch is generated after tests pass on every `main` push. Edit shared code on `main`. Its branch-specific README and environment template live in `hosting/` on main and are copied to the deployment root. Failed checks leave the previous hosting commit intact.

Use [console simulation](Console-commands) to check book delivery. See [delivery limits](Delivery-and-recovery) before relying on outage recovery.
