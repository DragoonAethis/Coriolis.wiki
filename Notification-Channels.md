Notification Channels allow you to send notes about certain events to external systems when they happen. For now, this is extremely simple.


## Sources

Basically, which events to send to a given channel. Each message sends a piece of human-readable Markdown to be consumed by the receiver.

- Ticket Used: Sent whenever a ticket has its status set to "Used". Sends the following message: `**{CODE}** - {PRICE if not paid else '☑️'} - {SOURCE} - {TYPE}`, for example: `**U1234** - 50.00EUR - Online - Standard Ticket` or `**X123** - ☑️ - Admin - VIP Ticket`. This is very useful for creating a multi-step on-site workflow, where multiple people must coordinate and know some info on incoming ticket numbers.


## Targets

Where the info should get sent to. This also dictates how the configuration must look like.

- Discord Webhooks: Sent to a Discord channel via a webhook. Edit any Channel you administrate -> Integrations -> Webhooks -> Add New -> Set it up however you want, and copy the Webhook URL into the following JSON: `{"url": "https://discord.com/api/webhooks/..."}`
