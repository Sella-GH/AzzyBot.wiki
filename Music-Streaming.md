# Add music streaming from AzuraCast
## Set it up
### AzzyBot settings
- Set the respective settings in here https://github.com/Sella-GH/AzzyBot/wiki/Misc-Settings#music-streaming

### Lavalink settings
- Open the `application.yml` file inside `AzzyBot/Modules/MusicStreaming/Files`
- Change the `password:` to your own password (not the default one)

## Add show lyrics feature
### Create a Genius developer account
- Open the following page and create a developer account `https://genius.com/api-clients`
- Then create a new application there and copy the `Client Access Token`
- Open the `application.yml` file inside `AzzyBot/Modules/MusicStreaming/Files`
- Replace "Your genius api key" with your token