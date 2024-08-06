## Read the changelog
- Look at the [releases](https://github.com/Sella-GH/AzzyBot/releases/latest) page and see if there is something important changed or new settings are added to either the [docker compose](./Azzy-2.0.0-Docker-Compose-Settings) or [AzzyBot](./Azzy-2.0.0-AzzyBot-Settings) settings files
- If none continue, otherwise read the changes and differ if they are important to you

## Shut down the bot
- Go into the [installation](./Azzy-2.0.0-Installation) directory of Azzy
- Execute `docker compose down`

## Update the bot
Execute only one of them
- `CURRENT_UID=$(id -u):$(id -g) docker compose up` or
- `CURRENT_UID=$(id -u):$(id -g) docker compose up -d`