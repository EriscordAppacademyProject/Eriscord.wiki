## USER AUTHENTICATION
### POST/user/new
* Add new user(signup)
### POST/session/new

## MESSAGES, DMs (CR)
### GET /:channelId/messages
* Loads all messages for a given channel
### POST/:channelId/messages
* Adds a message to a given channel

## SERVERS(CURD)
### GET/:UserID/joinedServers
* Return all the servers a given user belongs to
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