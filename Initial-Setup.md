The following are the complete steps to install Concord on your server.

1. Download and install the mod to your server.
   This step is the same as installing a regular mod.

1. Create a Discord bot and configure it with the correct permissions.
   1. Go to the [Discord Developer Portal, then Applications](https://discord.com/developers/applications).
   1. Click `New Application` at the top-right, near your avatar.
   1. Type a name for your new discord bot, tick the checkbox signifying your agreement to the [Developer Terms of Service](https://discord.com/developers/docs/policies-and-agreements/developer-terms-of-service) and [Developer Policy](https://discord.com/developers/docs/policies-and-agreements/developer-policy), and then click `Create`.
   1. Go to the `Bot` menu on the left, then click `Add Bot`, then click `Yes, do it!`.
   1. Copy the bot user's token by clicking `Copy`, and save this temporarily for the next step.
      - If you need to view the token again, click `Reset Token` to reset the token and view the newly generated token.
   1. Scroll down and activate the `Presence Intent`, `Server Members Intent`, and `Message Content Intent` switches, then click `Save Changes`.
   1. Go to the `OAuth2` menu on the left and click on the `URL Generator` sub-menu.
   1. Select the `bot` scope, then scroll down and select the following bot permissions: 
      - Under the `General Permissions` column: `Read Messages/View Channels`
      - Under the `Text Permissions` column: `Send Messages`.
   1. Copy the link using the `Copy` button, then paste into your browser's address bar.
   1. Select your server from the dropdown menu, then click Continue and follow the shown steps to add your bot to the server! (You must have the `Manage Server` permission in a server to see and select it from the dropdown menu.)

1. Start up your server (there will be a message in the console/log about Discord integration being disabled) and then nagivate to the config folder.
        
1. Paste your bot user's token into the `discord.token` setting, your server's ID into the `discord.guild_id` setting, and the ID of the chat channel you wish to use into the `discord.chat_channel_id` setting.
   - To get the IDs, open the channel in the server using the [Discord web client](https://discord.com/app), then look in the URL; the first number is the server ID, and the second number is the channel ID.
   - Alternatively, if you have `Developer Mode` enabled in your Discord client, right-click on the server avatar in the server list and click `Copy ID`.
   - Alternatively, if you have the `Manage Server` permission, open the `Server Settings` screen, click the `Widget` menu, then click the `Copy` button next to the `Server ID` field.

1. In your server console (or in-game as a server operator), run the `/concord enable` or `/concord reload` command to enable the Discord integration.