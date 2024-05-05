# What to do after the bot is installed?
## Create a new discord bot account
- Go to https://discord.com/developers/applications
- Create a new application
- Move to "Bot" in the sidebar
- Uncheck "Public Bot" for your own safety
- Check "Server Members Intent"
- Save everything

## Creating your bot url
- Copy "Application ID" from the Main site and generate a new Bot Token for your bot
- Insert the Bot Token inside your `appsettings.json`
- Replace `<ApplicationID>` in the following URL with your copied one:

`https://discord.com/api/oauth2/authorize?client_id=<ApplicationID>&permissions=268438528&scope=applications.commands%20bot`

Invite the bot to your server.