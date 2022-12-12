### Prerequisites
This document asssumes that you have set up a Reywen server container and that it either works, or returns the error 
`thread 'main' panicked at 'WebSocket protocol error: Connection reset without closing handshake', src/main.rs:121:25`
Both are acceptable and we can continue.
If there is a problem with creating the containers then create an issue.

### Editing configs
Reywen is modular and can house many different 'plugins' but by default there are 5.

#### reywen.json
This is the most important config, it houses the program's identification and administration details and is not tied to any plugin.
```json
{

	"token": "",
	"bot_id": "",
	"sudoers": []

}
```
- **TOKEN**: The Revolt bot's token
- **BOT_ID**: User ID for the bot
- **SUDOERS**: A vector (list) of user IDs that are permitted to run privileged commands or features

#### message.json
Configuration for the main messaging engine.
```json
{
	"enabled": true

}
```
- **ENABLED**: Turns the messaging engine off or on
#### plural.json
Configuration for the plural masquerade system.
```json
{
	"enable": false,
    	"channel_only": false,
    	"channel": "",
    	"db_usrname": "",
	"db_pswd": "",
    	"db_ip": "",
    	"db_port": ""
}
```
- **ENABLE**: Turns the messaging engine off or on
- **CHANNEL_ONLY**: used to limit plural to a single channel
- **CHANNEL_ONLY**: the channel for the above option ^
- **DB_USRNAME**: username for mongodb
- **DB_PSWD**: password for mongodb
- **DB_IP**: IP address for mongodb (should be localhost unless hosted externally)
- **DB_PORT**: port for mongodb (default is 27017)


#### shell.json
Configuration for Revolt SHell.
```json
{
	"enabled": false,
	"whitelist_sudoers": true,
	"bash_sudo":false,
	"channel":
	{
		"enabled": false,
		"channel": ""
	}
}

```
- **ENABLED**: turns the shell off or on
- **WHITELIST_SUDOERS**: limits shell to sudoers only (HIGHLY RECOMMENDED)
- **BASH_SUDO**: Does nothing, and will be removed in future
- **CHANNEL-ENABLED**: forces shell to only work in one channel
- **CHANNEL-CHANNEL**: then given channel for ^

#### bridge.json
Configuration for channel bridge. Bridge 'Bridges' the activity between two channels (on revolt only).

```json
{
	"enabled": false,
	"channel_1": "",
	"channel_2": ""

}
```
- **ENABLED**: turns the bridge off or on
- **CHANNEL_1**: first channel
- **CHANNEL_2**: second channel (the order does not matter)


