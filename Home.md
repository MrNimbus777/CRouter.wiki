# Documentation

## Simple setup

A simple setup implies that you have a system compatible with one of the pre-built versions of the from the [Realeses page](https://github.com/MrNimbus777/CRouter/releases). You have to simply download one of that compatible pre-builts and run it on your system. The app will automatically generate an example page and other related folders. 

If you don't need any plugins simply erase all the files from **/app/handlers/** without deleting the folder, this way app will start without the plugin system.


## Static files serving
The configuration file (.env) contains "DEFAULT_REQUEST_HANDLER=true" setting. In order to have a default static file serving feature you must keep this setting to true, otherwise app will generate a file named **"/app/custom_default_request_handler.cpp"** that will contain an example **handle()** function that you can edit by your need.
> Note: Remember that files are served from the **/public/** folder as root folder, therefore any references inside your static files should look like:
```html
<img src="/images/cat.png">
<script src="/script.js"></script>
```
> This requires files */public/images/cat.png* and */public/script.js* to exist.

## Plugin system
> **Requires** A C++ compiler (MSVC, LLVM, GCC...). You set the command pattern in the .env in "CMP_COMMAND" setting

How it works? You put a .cpp file in the **/app/handlers/** folder. The structure of file must respect this:
```cpp
#include <plugin.hpp>
#include <request.hpp>

class Plugin : public IPlugin {
   public:
    Response handle(Request& request) override {
        Response response;
        // do something with response
        return response;
    }
    bool isHeavy() override {
        return false;
    }
};

PLUGIN_EXPORT IPlugin* create() {    
    return new Plugin;
}
```
> Note: Both request.hpp and plugin.hpp will be generated on first lunch in **/app/headers/**.

To add a new plugin you need to create a new .cpp file in the handlers folder, and write the code according to the structure from above. If you look into **plugin.hpp** you will see that inside your IPlugin class extender you have access to `_LOGGER_` and `_WEBSOCKETS_` pointer variables. You can send log, warning or error messages to the main app via _LOGGER_. 
```cpp
#include <plugin.hpp>
#include <request.hpp>

class Plugin : public IPlugin {
   public:
    Response handle(Request& request) override {
        _LOGGER_->warning("Received a request!");

        Response response;
        return response;
    }
    bool isHeavy() override {
        return false;
    }
};

PLUGIN_EXPORT IPlugin* create() {    
    return new Plugin;
}
```

You can manage web sockets connections via _WEBSOCKETS_ by upgrading current connection to a websocket one and send messages to other web socket opened connections that are registered with a unique key. Example:
```cpp
#include <string>

#include <plugin.hpp>
#include <request.hpp>

class Plugin : public IPlugin {
   public:
    Response handle(Request& request) override {
        if(request.headers.at("Connection").find("Upgrade") != std::string::npos && request.headers.at("Upgrade") == "websocket") {
            auto ws = _WEBSOCKETS_->make_from_request(request);
            if(ws) {
                ws->registerKey("Some unique key");

                ws->setOnRecieve([this, ws](const std::string& mess) {
                    _LOGGER_->log("Message from WebSocket: "+mess);
                });
                ws->send("Hello WebSocket!");
            }
            return Response();
        }
        Response response;
        return response;
    }
    bool isHeavy() override {
        return false;
    }
};

PLUGIN_EXPORT IPlugin* create() {    
    return new Plugin;
}
```
### Custom Headers and Build Flags
* You can add any header files to **/app/headers/** and include them in your .cpp plugins. <br>
* You can also add custom build flags for a plugin by simply by putting on the first line of your .cpp file a text similar to the one from example:
```cpp
//cmp:-Wall -I"app/headers/rapidjson/include"
#include <plugin.hpp>
. . .
```