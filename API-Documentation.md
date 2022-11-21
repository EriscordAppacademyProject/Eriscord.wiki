## USER AUTHENTICATION
### POST/user/new
* Add new user(signup)
### POST/session/new

## MESSAGES, DMs (CR)
### GET '/channels/<int:channel_id>'
* Loads all messages for a given channel
### POST'/channels/<int:channel_id>'
* Adds a message to a given channel
### POST '/dms/<int:server_id>'
*Adds a DM to a DM server
### GET '/dms/<int:channel_id>'
* Loads all messages for a given DM Server

## SERVERS(CURD)
### GET'servers/<int:server_id>'
* Return a specific server
### GET 'servers/regular'
*returns all regular (non-DM) servers
### GET 'servers/DM'
*returns all DM servers
### POST/Servers/new
* Create new server
### PUT/Servers/:id
* update Server info
### DELETE/Servers/:id
* Delete a specific server

## CHANNELS(CURD)
### GET/:channelId
* loads a given channel's info
### POST/:ServerId/new
* Create a new channel on a server
### PUT/:ServerId/ChannelId
* Update a specific channel's information
### DELETE/:serverId/ChannelId
* Delete a server from a channel

## Web routes:
### landing page: '/'
### directs you to login or sign up
### Get channel from public server: 'channels/:serverId/:channelId'
### all servers auto direct you to the first channel