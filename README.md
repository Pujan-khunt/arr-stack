# Setup Instructions

## Authentication Setup

Authentication Method: Forms (Login Page)
Authentication Enabled: Enabled
Username: admin
Password: admin123

Auth needs to be setup for the following services:
1. prowlarr
2. radarr
3. sonarr
4. qbittorrent

For qbittorrent, a random password is generated and mentioned in the logs.
Use that to login and then update the password from:
Options > Web UI > Authentication > User > Password

## Root Folder for Sonarr and Radarr

Sonarr: `/data/media/Series`
Radarr: `/data/media/Movies`

First create the above directories inside the filesystem of Sonarr and Radarr containers by
opening a bash shell inside the container and using mkdir.

Go to settings and then under media management, the last section is Root Folders.

## Confiure Saving Management in qbittorrent
Go to qbittorrent > Options > Downloads > Saving Management:
1. Default Save Path: `/data/downloads`
1. Keep incomplete torrents in: `/data/downloads/incomplete`

## Create Categories in qbittorrent
In the left sidebar, under the Categories section right click and create the following categories:
1. movies (Save path: `/data/downloads/movies`, Incomplete Torrent Path: `/data/downloads/incomplete/movies`)
2. series (Save path: `/data/downloads/series`, Incomplete Torrent Path: `/data/downloads/incomplete/series`)

Use another path for incomplete torrents: "Yes"

## Setup Download Client for Sonarr and Radarr

Go to:
Settings > Download Clients > Plus Icon > Select qBittorrent.

Update the following details:
Host: qbittorrent (name of the docker container running qBittorrent)
Port: 8080 (Port exposed inside the docker container running qBittorrent)
Username: <username-used-in-qbittorrent>
Password: <password-used-in-qbittorrent>
Category: `movies` for Radarr and `series` for Sonarr

## Setup Flaresolverr for Prowlarr

Flaresolverr bypasses the bot prevention setup by torrent trackers like 1337x
to prevent bot abuse like Prowlarr. It mimics as a real user by opening a headless
chromium instance. Not all trackers require it, so only use for those trackers which do.
Since each request would require spinning up a chromium instance, the requests will be slow.

In Prowlarr:
Settings > Indexers > Plus Icon > FlareSolverr

Tags: bypass
Host: http://flaresolverr:8191/

When adding indexers to prowlarr which require flaresolverr proxy, add the tag `bypass`.

## Add Indexers In Prowlarr

Apply the following filter and add as many as you want:
1. Protocol: torrent
2. Language: en-us
3. Privacy: Public
4. Categories: Movies and TV

Add atleast the following ones:
1. 1337x (tags: bypass)
2. ExtraTorrent.st (tags: bypass)
3. kickasstorrents.to (tags: bypass)
4. LimeTorrents
5. MagnetCat (tags: bypass)
6. The Pirate Bay

## Sync Indexers From Prowlarr to Sonarr and Radarr

In Prowlarr:
Settings > Apps > Plus Icon:

1. Name: Radarr
2. Prowlarr Server: http://prowlarr:9696
3. Radarr Server: http://radarr:7878
4. API Key: Go to Radarr > Settings > General > Security > API Key, copy and paste it here.

1. Name: Sonarr
2. Prowlarr Server: http://prowlarr:9696
3. Sonarr Server: http://sonarr:8989
4. API Key: Go to Sonarr > Settings > General > Security > API Key, copy and paste it here.

## Jellyfin Setup

1. Server name: test-server
2. Username: admin
3. Password: admin123
4. Add media library: 
    1. Content Type: Movies, Folders: `/data/media/Movies`
    2. Content Type: Shows, Folders: `/data/media/Series`

## Setup Seerr

1. Choose `Configure Jellyfin`
2. Jellyfin URL: http://jellyfin:8096
3. Use SSL: NO
4. Email address: <email>
5. Username: admin
6. Password: admin123
7. Click on `Sync Libraries` and enable `Movies` and `Shows`.
8. Add Radarr Server:
    1. Default Server: YES
    2. Server Name: Radarr Main
    3. Hostname or IP address: http://radarr
    4. API Key: Go to Radarr > Settings > General > Security > API Key, Copy and paste it here.
    5. Click on Test to load other fields.
    6. Quality Profile: HD - 720p/1080p
    7. Root Folder: /data/media/Movies
9. Add Sonarr Server:
    1. Default Server: YES
    2. Server Name: Sonarr Main
    3. Hostname or IP address: http://sonarr
    4. API Key: Go to Sonarr > Settings > General > Security > API Key, Copy and paste it here.
    5. Click on Test to load other fields.
    6. Quality Profile: HD - 720p/1080p
    7. Root Folder: /data/media/Series

