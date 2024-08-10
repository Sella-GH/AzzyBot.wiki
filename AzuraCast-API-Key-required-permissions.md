## Introduction
In AzzyBot 2.0 you can use up to two API keys per station. Why this? You may ask - easy!

>[!IMPORTANT]
>I strongly recommend you to create an own user and own role just for the bot! Therefore you can monitor inside the Audit Log what the bot does. This is a very important step for the security of your instance.

### The Admin API Key
The first API key is used to manage general administrative things of your instance and your stations. Like...
* Getting useful information about your station to work with inside the commands
  * Does it play actively music right now?
  * Does it utilize AutoCue?
  * Does it utilize HLS streaming?
  * Does it have the option to write playlists back to liquidsoap active?
  * Does it allow users to request songs?
  * Does it set it's own value for the song request threshold which should be respected?
* Retrieving Hardware Stats by your instance
* Starting and stopping the station
* Updating your instance
* Viewing system logs to present them you

To work issue-free the user for the _admin API key_ should have the following **global** permissions inside AzuraCast
<details>
  <summary>Permissions</summary>
  <ul>
    <li>All Permissions (only for the update check since this is hidden)</li>
    <li>View Administration Page</li>
    <li>View System Logs</li>
    <li>Administer Stations</li>
  </ul>
</details>

>[!NOTE]
>If you decide to give the bot the "All Permissions" permission then you only need that one. However you should only do this when you want the bot to notify you about updates.

### The Station API Key
The second key used (preferably when doing things which involves stations) is the station API key. The general use case for this one is...
* Checking if a song is already played in the last few minutes
* Deleting song requests
* Retrieving information about which songs are requested already
* Retrieving the current queue of songs
* Retrieving the music files to populate a JSON file cache to determine if files have been changed or not
* Retrieving the playlists
* Retrieving the songs which are available to request
* Retrieving the status of the station
* Skipping a song

To work issue-free the station API key should have the following permissions
<details>
  <summary>Permissions</summary>
  <ul>
    <li>View Station Page</li>
    <li>View Station Reports</li>
    <li>Manage Station Broadcasting</li>
    <li>Manage Station Media</li>
  </ul>
</details>

### API Endpoints Used
If you want an overview which API endpoints the bot accesses, look here
<details>
  <summary>API Endpoints</summary>

  ### Administrative Endpoints
  <ul>
    <li>/api/admin/logs</li>
    <li>/api/admin/log/id</li>
    <li>/api/admin/server/stats</li>
    <li>/api/admin/status</li>
    <li>/api/admin/stations</li>
    <li>/api/admin/station/id</li>
    <li>/api/admin/updates</li>
  </ul>

  ### Station Endpoints
  <ul>
    <li>/api/station/id/history</li>
    <li>/api/station/id/playlists</li>
    <li>/api/station/id/playlist/id</li>
    <li>/api/station/id/queue</li>
    <li>/api/station/id/status</li>
    <li>/api/station/id/reports/requests</li>
    <li>/api/station/id/files</li>
  </ul>
</details>