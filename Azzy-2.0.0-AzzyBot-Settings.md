# AzzyBotSettings-Docker.json
> [!IMPORTANT]  
> This wiki page is always up-to-date for the newest AzzyBot version! In older versions you may not be able to use all settings which are described here.

## Where to find
Look inside the AzzyBot/Settings folder

## The settings explained
### General
|Name|Description|Type|Default|Required?|
|-|-|-|-|-|
|BotToken|Here you have to enter your bot token.|string|null|yes|
|ServerId|The server id of the future administrative server.|number|0|yes|
|ErrorChannelId|The channel id of the general error channel.|number|0|yes|
|NotificationChannelId|The channel id of the general notification channel.|number|0|yes|
|BotAnnouncementChannelId|The channel id where the bot will place a copy of the message sent by `admin send-bot-wide-message`.|number|0|no|

### Database
|Name|Description|Type|Default|Required?|
|-|-|-|-|-|
|EncryptionKey|The encryption key for sensitive data inside the database.|string|null|yes|
|NewEncryptionKey|If you want to change your encryption key, enter the new one in here.|string|null|no|
|Host|If you use an existing database host, enter the Hostname or IP.|string|null|no|
|Port|If you use an existing database host, enter the port.|number|null|no|
|User|If you use an existing database host, enter the user.|string|null|no|
|Password|If you use an existing database host, enter the password of the user.|string|null|no|
|DatabaseName|If you use an existing database host, enter the database name.|string|null|no|
|DatabaseVersion|Specify this if you want tailored SQL commands strictly optimized for your database version. Remember that the version must be entered like this: "15.0"|Version|null|no|
|UseSsl|Decide if you want to encrypt your database connection with SSL.|bool|null|no|
|SslMode|Decide which SSL Mode to use. Available Options: Disable, Allow, Prefer, Require, VerifyCA, VerifyFull|string|Prefer|no|
|SslRootCert|Specify the name of the root CA certificate of your server, if it's not installed on your machine.|string|null|no|
|SslCert|Specify the name of the client certificate of your machine.|string|null|no|
|SslPassword|Specify the password of the client certificate you used above.|string|null|no|
|SslNegotiation|If you use PostgreSQL 17 and above you can specify `direct` here, otherwise leave it as is.|string|postgres|no|

If you have specified a value for `SslRootCert` or `SslCert`, put your certificate file in the `AzzyBot\Certificates` folder of the downloaded docker.zip!

### Discord Status
|Name|Description|Type|Default|Required?|
|-|-|-|-|-|
|Activity|0 = Playing, 1 = Streaming, 2 = ListeningTo, 3 = Watching, 5 = Competing|number|2|no|
|Doing|Set your bot's doing via simple text.|string|"Music"|no|
|Status|0 = Offline, 1 = Online, 2 = Idle, 4 = DoNotDistrub, 5 = Invisible|number|1|no|
|StreamUrl|Set your bot's streaming URL when Streaming is used as an activity. This has to be a valid URL!|url|null|no|

### Music Streaming
|Name|Description|Type|Default|Required?|
|-|-|-|-|-|
|LavalinkHost|If you use an existing lavalink host, enter the Hostname or IP.|string|null|no|
|LavalinkPort|If you use an existing lavalink host, enter the port.|number|null|no|
|LavalinkPassword|If you use an existing lavalink host, enter the passphrase.|string|null|no|

### Integrated Updater
|Name|Description|Type|Default|Required?|
|-|-|-|-|-|
|DisplayChangelog|Set to `true` if you want to see the changelog of Azzy changes when a new release is published.|bool|true|yes|
|DisplayInstructions|Set to `true` if you want to see instructions on how to update Azzy when a new release is published.|bool|true|yes|

## Use Azzy with an existing database or lavalink server
You will find a file like [this](https://github.com/Sella-GH/AzzyBot/blob/main/src/AzzyBot.Bot/Settings/AzzyBotSettings-Docker.json) there.
This file was slimmed out to the only necessary settings which are needed to run the bot.

If you use an already set up database or lavalink server in another container, then you have to change the settings accordingly. Use [this file](https://github.com/Sella-GH/AzzyBot/blob/main/src/AzzyBot.Bot/Settings/AzzyBotSettings.json) instead as it gives you all the needed settings to get the bot running there.