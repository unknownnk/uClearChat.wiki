Welcome to the official uClearChat documentation.

### Introduction
**What's uClearChat?**

Also named unknownn's clearchat, uClearChat is probably the best and the most advanced ClearChat plugin at the time. uClearChat is a fully updated, configurable and useful chat management plugin. Its most important features include:
* Admins can clear the global chat
* Players can clear their own chat ussing a command
* Admins can disable and enable the global chat
* When an admin clears the global chat he and the rest of the staff will not be affected by the chat deletion.
* Features can be enabled and disabled from the config.yml
* The configuration file is explained and every line has its own tutorial

The plugin is completly free and frequently updated. The plugin was built for **1.8-1.14.4** Spigot, Bukkit and PaperMC.

### Installation
1. [Download the plugin](https://neterror.pw/uclearchat) and drop it into the plugins folder of your server. Now should have a jar file inside the plugins folder.
2. Start your server to let the plugin run for the first time. After it was sucessfuly loaded you should see a folder named "uClearChat" inside your plugins folder. There's a config inside.
3. The config.yml file (inside the plugins folder) will let you customize the plugin. You will be able to enable and disable features, change messages and even change the permissions. If you don't want to change what's inside the configuration file it's alright. The plugin works out of the box so you don't need to do any additional setup.
4. If you're using a permissions manager like GroupManager, LuckPerms or PermissionsEX you may want to setup the permissions. By default, the admin permission is _uclearchat.admin_. You can see below what it does and what other permissions you can use.
5. Start using the plugin — let your staff know you added a new plugin and teach them to use it.

### Usage, Commands and Permissions
The plugin is very easy to use. In fact, all you have to do is to write in-game /cc help. This command will show you what commands do you have. The following list will help you understand the commands, their required permissions and what they do:
***

**/cc help** alias /clearchat help: This command will display the help menu.

Required permission: none


***

**/clearchat**: This command will let the players clear their own chat. No permissions is required here because your players can already clear their own chat using F3+D.

Required permission: none

***

**[Staff]** **/cc all** alias /clearchat all: This admin command will let your staff clear everyone's chat.

Required permission: ```uclearchat.admin```