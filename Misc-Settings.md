# Core
|Name|Description|Default|
|-|-|-|
|LogLevel|The higher the level the fewer the log entries. Use the following: 1, 2, 3, 4, 5|2|
|BotToken|Discord bot token from the developer portal|Empty|
|ServerId|Server ID of the server if Azzy will be only used in one|0|
|OwnerUserId|Discord User ID of a mentioned user and who is permitted to do something|0|
|ErrorChannelId|Discord Channel ID of the error channel|0|
|AdminRoleId|Discord role ID of the Admin role|0|
|BotStatus|0 = Offline, 1 = Online, 2 = Idle, 4 = DoNotDistrub, 5 = Invisible|1|
|BotActivity|0 = Playing, 1 = Streaming, 2 = ListeningTo, 3 = Watching, 5 = Competing|2|
|BotDoing|Set your bot's doing via simple text|Music|
|BotStreamUrl|Set your bot's streaming URL when Streaming is used|Empty|
|UpdateCheckInterval|Set the interval of automatic update checks = 0 Daily, 1 Weekly|0|

# AzuraCast
|Name|Description|Default|
|-|-|-|
|ActivateAzuraCast|Activate the AzuraCast Module|false|
|AutomaticFileChangeCheck|Activates the AzuraCast check if some files have been added or removed|false|
|AutomaticServerPing|Activates a regular ping of the azuracast server|false|
|AutomaticUpdateCheck|Activates the AzuraCast Update check|false|
|AzuraApiKey|API key of the AzuraCast music server|Empty|
|AzuraApiUrl|URL of the API from the AzuraCast music server|Empty|
|AzuraStationKey|Station ID of the station on the AzuraCast music server|0|
|MusicRequestsChannelId|Discord Channel ID of the music request channel|0|
|OutagesChannelId|Discord Channel ID of the outages channel|0|

# Club Management
|Name|Description|Default|
|-|-|-|
|ActivateClubManagement|Activate the Club Management Module|false|
|AutomaticClubClosingCheck|Activate the automatic club closing check during night time|false|
|ClubClosingTimeStart|Set the time when the club closing timer should start (24h system)|02:00:00|
|ClubClosingTimeEnd|Set the time when the club closing timer should end (24h system)|20:00:00|
|AzuraAllSongsPlaylist|Playlist ID for the All Songs playlist|0|
|AzuraClosedPlaylist|Playlist ID for the Closed playlist|0|
|ClubNotifyChannelId|Discord Channel ID of the notification channel|0|
|StaffRoleId|Discord role ID of the Staff role|0|
|CloserRoleId|Discord role ID of the Club-Closer role|0|
|EventsRoleId|Discord role ID of the Events role|0|