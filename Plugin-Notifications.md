# Notifications

Pushes a notification for machine events — alarms, job completion, connection loss, and more — even when you're not looking at the browser tab. No OS-level setup needed, just picking one provider below and getting its credentials.

## Choose one provider

### ntfy.sh (easiest — free, no signup)
1. Pick a topic name that's hard to guess — anyone who knows it can read your notifications, since there's no authentication.
2. Install the [ntfy app](https://ntfy.sh/) (iOS/Android) or just open `https://ntfy.sh/<your-topic>` in a browser, and subscribe to that same topic.
3. In the plugin, set **Server URL** to `https://ntfy.sh` (or your own self-hosted ntfy server) and **Topic** to the name you picked.

### Discord webhook (free)
1. In your Discord server: **Channel Settings → Integrations → Webhooks → New Webhook → Copy Webhook URL**.
2. Paste that URL into the plugin's **Webhook URL** field.
3. Notifications show up as a message in that channel — handy if you or your shop already live in Discord.

### Telegram bot (free)
1. Message **@BotFather** on Telegram to create a new bot; it gives you a **Bot Token**.
2. Send your new bot any message (it can't message you first).
3. Open `https://api.telegram.org/bot<token>/getUpdates` in a browser to find your numeric **Chat ID** in the response.
4. Enter both the Bot Token and Chat ID in the plugin.

## Configuring the plugin

In the app: **Plugins → Notifications → Configure**, pick a provider, fill in its fields, then use **Send Test Notification** to confirm it actually arrives before relying on it.

### Which events notify you

All six are on by default — turn off whichever you don't want:

| Event | What it means |
|---|---|
| Pi/app came online | The service (re)started |
| CNC alarm triggered | Includes the alarm description |
| Job finished successfully | A run completed cleanly |
| Job stopped manually | You clicked Stop |
| Job stopped due to an error | The job aborted on an error |
| Connection to the controller lost unexpectedly | Serial connection dropped without you disconnecting |

## Troubleshooting

- **Test notification never arrives (ntfy)** — double-check the topic name matches exactly on both ends (the app's Topic field and whatever you subscribed to), and that the app is set to `https://ntfy.sh` unless you're self-hosting.
- **Test notification never arrives (Discord)** — the Webhook URL field is stored as a password field (hidden after entry); re-paste it if you're not sure it saved correctly.
- **Test notification never arrives (Telegram)** — you must message your bot first; Telegram bots can't initiate a conversation, so if you never sent it a message, there's no chat for it to reply into.
