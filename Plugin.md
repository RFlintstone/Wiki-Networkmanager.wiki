## Common problems and how to fix them.

_**Could not load player group error**_

[WARN]: [NetworkManagerBridge] Could not load stored player group, group does not exist
[ERROR]: Could not pass event PlayerJoinEvent to NetworkManagerBridge v1.8.2
Full error: https://pastebin.com/juj6RcKt

Then just delete all tables that starts with: nm_permission in your database and then restart bungee. If this doesn't work then wait a couple of minutes and try again.


_**I made a change to the config.yml (bungee/bridge plugin) but the plugin doesn't work how it should work**_

Well, we assume you connected to the database correctly w/ both the webinterface and plugin. 
Just wait and restart the servers were you installed the bridge and bungee plugin, Networkmanager isn't magic you know. 