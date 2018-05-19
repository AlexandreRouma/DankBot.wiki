## Intro
This page will tell you how to create your own plugins and load them on DankBot ! it can be usefull if you want custom commands but don't want to change the source code itself.

## How it works
When DankBot starts, it looks for the files in the `plugins/` folder. Then, it loads it and verifies that it is valid and call its `_load()` function.

## How about a little example
Here is the classic "Hello World" example for DankBot
```JS
var Discord = require("discord.js");
var PluginManager = require("../plugin-manager");
var client;

var _plugin_info = { // All of these need to be present, but doesn't need to be filled in (except if "REQUIRED")
    name: "hello-world",                                     // Plugin name (REQUIRED)
    author: "xX_WhatsTheGeek_Xx",                            // Plugin author 
    url: "https://github.com/AlexandreRouma/DankBot",        // Plugin URL (github/wiki/info page/etc...)
    version: "1.0",                                          // Plugin version
    description: "Hello World plugin !",                     // Plugin description
    additional_info: {                                       // Additional info about the plugin (doesn't have to contain anything)
        what_you_want_here: "hey !"
    }
}

module.exports._plugin_info = _plugin_info;

module.exports._load = function (_client) {
    client = _client;
    //                                 Name     Alias     Usage          Description     AdminOnly  Function  Plugin Info
    PluginManager.registerCommand("HELLOWORLD", "HW", "helloworld", "Say 'Hello World' !", false, helloworld, _plugin_info);
}

function helloworld(client, message, msg, args) {
    message.channel.send("Hello World"); // Send back "Hello World"
}
```
## API Documentation
You can use any library you want. You just need to install it to DankBot using `npm install --save [name]` and `var name = require("name")` it like usual.


## Requirements
1. Plugin MUST contain a `_plugin_info` that contain a valid name (Only lowercase, numbers, _ and -)
2. File must end in `.js` obviously
3. Use a seperate `resources` directory for the plugin's config/resource files. (eg: `MyPlugin/resources/config/config.json`)