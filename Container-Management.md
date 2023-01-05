### Prerequisites
This document asssumes that you have set up a Reywen server container and that it either works, or returns the error 
`thread 'main' panicked at 'WebSocket protocol error: Connection reset without closing handshake', src/main.rs:x:x`
Both are acceptable and we can continue.

If there is a problem with creating the containers then create an issue.

### Rebooting
The bot will crash eventually, this is true for any bot. So make sure that when it does the reywen is able to reboot quickly
#### Docker
I don't use docker and for now I can't help, sorry
#### Podman
While podman doesn't have any services for keeping bots online persistently, there is a script for creating systemd services for containers
https://www.youtube.com/watch?v=AGkM2jGT61Y
