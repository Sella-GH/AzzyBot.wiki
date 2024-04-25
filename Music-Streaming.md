# Add music streaming from AzuraCast
## Set it up (docker)
### AzzyBot settings
- Set the respective settings in here https://github.com/Sella-GH/AzzyBot/wiki/Misc-Settings#music-streaming
- Uncomment the following lines by removing the `#` in `docker-compose.yml` in the root directory
```
#include:
#  - ./AzzyBot/Modules/MusicStreaming/Files/docker-compose.yml
[...]
#    depends_on:
#      - lavalink
#    networks:
#      - lavalink
```

## Set it up (native)
### AzzyBot settings
- Set the respective settings in here https://github.com/Sella-GH/AzzyBot/wiki/Misc-Settings#music-streaming

## Add show lyrics feature
### Create a Genius developer account
- Open the following page and create a developer account `https://genius.com/api-clients`
- Then create a new application there and copy the `Client Access Token`
- Open the `application.yml` file inside `AzzyBot/Modules/MusicStreaming/Files`
- Replace "Your genius api key" with your token