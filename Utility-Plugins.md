# Introduction
Utility plugins are plugins that don't add any features for the end user, instead they are tools for developers.


## lreywen
*I don't remember why its called lreywen*

Provides non essential abstraction for the RevX2 library
For example, in order to send a message to the Revolt API Revolt requires a long list of (usually empty) fields. but the function `send` can be used to simply send content to a channel without filling out fields that are usually unnecessary.
### Examples
rev_send
```rust
let payload3 = RMessagePayload {
       content: Some(String::from("hewoo!!")),
       attachments: None,
       replies: None,
       masquerade: None,  
     };
     
     rev_send(&auth.token, &input_message.channel, payload3).await;
```
send
```rust
send(&auth.token, input_message, "hewoo!!").await;
```