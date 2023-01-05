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