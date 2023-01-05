# Introduction
Feature plugins in Reywen are plugins that do things
these include message, e6, bridge, plural and shell



## Bridge
### Description
Bridge 'bridges' the messages between two Revolt channels, unlike Automod's bridge this system is not usable on Discord and does not store a database of messages (so editing messages is impossible).
### Starting
All that is required for bridge is to enable it, and set the two bridging channels
in config/bridge.json
```json
{
	"enabled": false,
	
	"channel_1": "",
	"channel_2": ""
}
```

## E6
### Description
E6 is a http utility for interacting with e621 and websites with an identical system. (e.g. e926)
### Starting
Starting e6 simply requires the bot to be turned on, by default no NSFW is permitted through the bot but this can be overridden by changing the URL at `config/e6.json`.
```json
{
    "enabled": false,
    
    "url": "https://e926.net"
}
```
### Usage
For now there is only one command for E6
`?e search <query>`
This will fetch the search result and send an embedded link. 