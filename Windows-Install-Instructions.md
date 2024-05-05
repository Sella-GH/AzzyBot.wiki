# How to install Azzy?
## Install .NET 8 runtime
- Download the latest .NET 8.0.x Runtime version from https://dotnet.microsoft.com/en-us/download/dotnet/8.0 in the respective ARM64 or x64 architecture
- Execute the downloaded installer
- Check if there's a folder called `8.0.x` in `C:\Program Files\dotnet\shared\Microsoft.NETCore.App`

## Install Adoptium OpenJDK Runtime 17 LTS (x64 only!)
> [!IMPORTANT]
> Only do this if you want to use the [Music Streaming](https://github.com/Sella-GH/AzzyBot/wiki/Music-Streaming) module!

- Download the latest OpenJDK Runtime 17 LTS JRE version as .MSI from https://adoptium.net/temurin/releases/?os=windows&version=17&package=jre&arch=x64
- Execute the downloaded installer
- Check if there's a folder called `Eclipse Adoptium` in `C:\Program Files`

## Download the latest release
- Go to the [releases](https://github.com/Sella-GH/AzzyBot/releases) page
- Download the latest version called `release-win-YOUR_ARCHITECTURE.zip`
- Upload the file to the server
- Unzip the file on your server

## Adjust the required settings to your likings
- Get yourself an overview about all of the [settings](https://github.com/Sella-GH/AzzyBot/wiki/Settings)
- Open the file `/path/to/AzzyBot/appsettings.json`
- Adjust all settings as you want
- Save the file

## Do the post-install-steps
- Follow the instructions here: https://github.com/Sella-GH/AzzyBot/wiki/After%E2%80%90Install-Steps

## Start the bot
### Run normally
- Execute the `AzzyBot.exe`