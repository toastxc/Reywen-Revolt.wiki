## RevX (Reywen X Revolt) 
is the primary library for interacting with Revolt via http requests, RevX is not feature complete but covers most important features for interacting with Revolt. These include:
- rev_user
- rev_send
- rev_del

As well as support libraries such as 
- rev_convert_reply

We plan on expanding RevX to have more functionality in future, but for now sending messages, reading user details and deleting messages is more than enough. There was a previous version of RevX, instead of using the library 'reqwest' it invoked curl in a shell... For obvious reasons this method was abandoned.

These functions by themselves are difficult to use and require data structures just to use, because of this there is an abstraction layer for developers called lreywen.

### Example

#### rev_send() 
```rust
// both auth and input_message are predefined

let payload = RMessagePayload {
   content: "Hello World!".to_string(),
   attachments: None,
   replies: None,
   masquerade: None,
}

let send_message = rev_send(auth, input_message, payload).await;
```
#### send() 
```rust
// both auth and input_message are predefined

let send_message = rev_send(auth, input_message,"Hello World!".to_string()).await;

```
send() is used for just sending messages as the bot, but for anything more complicated rev_send is needed.