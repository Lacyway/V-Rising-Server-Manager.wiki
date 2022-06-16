The server manager supports webhooks from Discord. To get started, you need to create a webhook on your Discord server. On Discord go to Server Settings > Integrations > Webhooks.

Click 'New Webhook' and give it a name, in my example I will use 'VSM'. Select a channel on the right to send the messages to. In my example I created a channel named #webhook and used that.

![WebhookExample](https://i.imgur.com/4GlA68l.png)

Click 'Copy Webhook URL' and go back to the server manager. Click `Manager Settings` and go to the `Webhook` tab. Tick the `Enable Discord Webhook` checkbox and paste the URL below. Click on `Test` and check if you receive a message on the selected channel. If not, try saving and then opening up the settings again. Try to run a test now.

You can customize each message for a certain event. If you want to disable it, leave the entire field blank. In the example below, the event that fires when the server waits 5 minutes to restart for an update is never sent to the channel.

![WebhookMessageExample](https://raw.githubusercontent.com/Lacyway/V-Rising-Server-Manager/master/Resources/wiki/wiki5.png)