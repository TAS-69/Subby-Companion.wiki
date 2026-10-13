# Delivery and recovery

Unacknowledged deliveries are retained across restarts, with a limit of 100,000 pending events per installation. A full buffer stops intake for that channel and reports the problem; reconnect Minecraft promptly. Acknowledged deliveries and service duplicate IDs are retained for 30 days. Minecraft also keeps its own durable duplicate IDs.

The buffer covers Minecraft outages while the Companion remains connected to Twitch. Twitch does not replay events missed during a Companion or Twitch outage. Automatic renewals are not shared resubscription messages. Gift recipients do not include a reliable gift giver field; gift batch events report the giver separately. “First chat” means first observed by this installation of the service, not the viewer’s first ever message.
