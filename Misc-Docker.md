# What's different between Docker and native?
## Installation
The Installation method is greatly different. Docker is made to be easy and so we try to hold the installation and using of Azzy easy as possible. Although we can't do it every time.
Please use the [instructions](https://github.com/Sella-GH/AzzyBot/wiki/Docker-Install-Instructions) in the wiki if you need help.

## Music Streaming Module
Lavalink (our local music provider) is included as a separate docker image. This means that the functionality *could* change if you use Docker. Although it shouldn't do that.

## Settings
Some settings are not needed or are not supported inside Docker.
Like the following:
- AzuraCast / `Ipv6Available`
  - As of now we do not support IPv6 inside Docker. Please use the native version instead.

## Updates
During the fact that docker images are static and need to be updated manually, the mechanism for Docker updates is different.
Please follow the [instructions](https://github.com/Sella-GH/AzzyBot/wiki/Docker-Update-Instructions) in the wiki if you need help.