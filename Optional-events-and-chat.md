# Optional events and chat

The default permission is `channel:read:subscriptions`. Optional event types request additional Twitch permissions during pairing. Reconnect and approve the new permissions after changing the selected events. Minecraft must enable Advanced interactions before selecting extra events or running rules.

The optional chat interface requires the `bot` event permission and an authenticated request to `/v1/bot` to enable it. Styles are `silent`, `cute`, `professional`, `chaotic`, and `custom`. Custom feedback supports `{user}` and `{months}`. Replies are limited to one every five seconds.

`!subby pause`, `!subby resume`, `!subby status`, and `!subby lastsub` require broadcaster or moderator badges from Twitch EventSub. `!book` and `!supporters` provide public explanations. Pause and resume control optional Minecraft effects; subscription names continue recording. Chat messages are never used to infer subscriptions.
