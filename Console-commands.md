# Console commands

Start the latest Companion version. Enter these commands directly in its process console (including the Falix console), replacing `YOUR_TWITCH_USERNAME` with the connected streamer's Twitch username:

```text
subby channels
subby test sub YOUR_TWITCH_USERNAME TestViewer
```

The second command sends a simulated Tier 1 subscription through the normal delivery buffer. Minecraft records **[TEST] TestViewer** in its subscriber book and history. Any matching optional rules run with their usual safety settings and cooldowns. Offline Minecraft installations receive the event when they reconnect. This does not create or purchase a Twitch subscription or contact Twitch to generate an event.

If exactly one Twitch channel is linked, `subby test sub` uses that channel and the default name `TestViewer`. For another tier, use `subby test sub YOUR_TWITCH_USERNAME TestViewer 3`. A Twitch username targets all of its linked Minecraft installations; use an installation ID from `subby channels` in its place to test only that installation. `subby help` lists the commands.

This is a recorded test entry. Hide its name from the current Minecraft book with `/subby remove subby_test_testviewer`. The private journal and existing archive copies retain their history. Minecraft's own local effect preview is separate.
