## Introduction
The best way to develop for Reywen is with a plugin

### Scope limitations of plugins
All plugins under the current schema are subject to the same rules
- functions are started and stopped on websocket message
- plugins are asynchronous
- plugins receive the websocket's input message and a config json (anything else must be derived yourself)


### Structure
Plugins follow a filesystem based structure.


configurations can be hardcoded or imported on websocket from `src/config/<name>.json
The benefit of this system is that plugin configs can be changed at runtime without needing to restart


All plugins are stored at `src/plugins/<name>.rs` and are called in `src/main.rs`

## Creating files
### Plugin file
Rename this to whatever you want
```bash
touch src/plugins/example.rs
```
### Plugin content
This is the bare minimum required for a plugin
```rust
pub async fn example_main(auth: Auth, input_message: &RMessage) {
    todo!()
}
```
### Adding to main
Simply add example_main to the plugin tokio join


note: If you plan to never use some of these plugins feel free to remove them from the entry, it will reduce filesize and compile timme
```rust

  tokio::join!(
      example_main(auth.clone(), &message)
}
```
## Next steps
This is enough to get started with Reywen.

For guides on how to use the libraries and methods check [here](https://github.com/toastxc/Reywen-Revolt/blob/main/example/plugin.rs ) 

