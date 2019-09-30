```yml
##############################################################
#                                                            #
#         _____ _                  _____ _           _       #
#        / ____| |                / ____| |         | |      #
#  _   _| |    | | ___  __ _ _ __| |    | |__   __ _| |_     #
# | | | | |    | |/ _ \/ _` | '__| |    | '_ \ / _` | __|    #
# | |_| | |____| |  __| (_| | |  | |____| | | | (_| | |_     #
#  \__,_|\_____|_|\___|\__,_|_|   \_____|_| |_|\__,_|\__|    #
#                                                            #
#                                                            #
##############################################################

# Thank you for downloading my plugin.

# Welcome to the configuration file for unknownn's ClearChat. You can
# find below some information about your current download.

# Plugin name: unknownn's ClearChat
# File name: uClearChat-1.0.jar
# Version: 1.0-BETA
# Price: Free
# License: Nothing may be done with this work without explicit permission.
# Created by: unknownn, Arthed
# [!] Support, feedback and offers: unknownnk@protonmail.com
# unknownn on SpigotMc: https://www.spigotmc.org/members/unknownn.795423/
# Copyright © 2019 unknownn. All rights reserved. 
# No permissions are granted. Do not distribute. Do not republish. Do not
# edit any other file excepting this one. Do not publish this plugin on any
# website and never claim it's yours. Enjoy the plugin!

#########################################
#                                       #
#             Enable/Disable            #
#                                       #
#########################################

# If you don't want to have some features of the plugin on your server
# that's how you disable it: set the value to false for disable and to
# true for enabled. Don't forget to reload the config.

# Your admins might want sometimes to disable the chat so your players can hear
# what they have to say. This feature is useful and recommended. Only your staff
# will be able to use it. The chat can be reactivated at any time by your staff.
enable-chat-disable: true #For future updates*

# The most important feature of this plugin: being able to clear the chat.
# Honestly this option shouldn't exist but you can disable it if you want.
# If you set this to 'false' your staff will not be able to clear the chat anymore.
enable-clear-chat: true #For future updates*

# Show a notification message ONLY TO THE ADMINS when a new update is avaiable.
# You should not disable this if you want improved and new features.
notify-updates: true

# Prevent the staff abusing the commands by logging the use of this repeated plugin
# commands in a text file. Very useful if you want the players to feel good on your server.
log-staff-actions: true #For future updates*

#########################################
#                                       #
#               MESSAGES                #
#                                       #
#########################################

# Main ClearChat Messages

# This message will be shown when an admin deleted everybody's chat.
global-clear: '&c[uClearChat] The chat was cleared by %operator%!'
# This message will be shown to the player whose chat was deleted by an admin.
cleared-by-admin: '&d%operator% cleared your chat!'
# This message will be shown to the players that clear their own chat.
self-clear: '&aYour chat has been cleared!'
# This message will be shown to the rest of the staff so they can see when a fellow admin deleted
# the chat of a player. This is a very efficient method to prevent the staff abuse.
admin-executed-command: '&b%operator% cleared %victim%''s chat.'
# This message will be shown if an user does't have the permission to execute an admin command.
no-permission: '&4You are not allowed to do that!'

# MuteChat messages

# This will let everyone know an admin disabled the global chat. 
chat-disabled: '&cThe global chat has been disabled by %operator%.' 
# This message will be shown when a player sends a message while the chat is muted. Only he will see the message.
chat-is-muted: '&6The global chat has been disabled by an admin. Your message was not sent.'
# Players will see this message when the global chat is enabled again by an admin.
chat-enabled: '&6%operator% enabled the global chat!'

# Admin Messages
# This is the reload message. It will be shown to the admins when they reload the
# configuration of the plugin using /clearchat reload (/cc reload).
reloaded: '&aThe plugin was successfully reloaded.'
# The admins will see this message when an update for the plugin is avaiable.
new-update: '&6There is a new update avaiable for the uClearChat plugin! Download it from: %update%!'
# When a staff members attempts to delete the chat of an admin (who has the clearchat.admin permission)
# the plugin will not let him do that. If your log is enabled, the attempt will appear at the top of
# the log as a priority. The admin (victim) will also be notified about what the staff member tried to do.
# This is to prevent the staff abuse.
not-allowed-to-clear: '&4Please do not try to abuse this command. %victim% has been notified about that and your action was logged.'
# If a staff member attempts to clear an admin's chat, the admin will receive this message. This is to prevent the staff abuse.
attempted-to-clear-admins-chat: "&c%operator% attempted to clear your chat. Your chat will not be cleared because you're an admin. Only you can see this message."
# This message will be displayed in the console if the console attempts to clear its own chat.
in-game-only: '&cYou can''t execute this command in the console. In-game only.'
# Admins will keep their chat if the global chat is cleared. They will also see the following message.
admins-keep-chat-on-global-clear: '&aThe global chat was cleared by %operator%. However, because you are an admin this will not affect you.'

# Help Menu
# / uClearChat Help /

# uClearChat v1.0-BETA
# Author: unknownn
# SpigotMc: http://bit.ly/unknownn
# Github:https://github.com/unknownnk
# E-mail: unknownnk@protonmail.com

# /clearchat: Delete your own chat.
# /cc all: Delete the global chat.
# /cc help: Open this menu.
# /cc reload: Reload the configuration.
# /togglechat: Disable/enable the chat.


# Error Mesages
invalid-player: '&cThere is no player named %victim%.'

#########################################
#                                       #
#              PERMISSIONS              #
#                                       #
#########################################

#This is the admin permission. It gives access to /cc all (clear everyone's chat),
# /clearchat (clear your own chat), /disablechat (disable the chat for non-admins) and
# /enablechat (re-activate the chat after it was disabled).
# Users with this permission will also be able to speak while the chat is disabled.
admin-permission: 'uclearchat.admin'
# Speak while disabled is a permission which was created for low-rank staff. This is
# not necesarry for the users who already have the 'clearchat.admin' permission as it
# does the same thing. You can give it to helpers because you may not trust them enough
# to give them the admin permission or maybe to the vip ranks but this is up to you. 
# Users with this permission will be able to speak when the chat is disabled.
speak-while-disabled-permission: 'clearchat.speakwhiledisabled' # For future updates*

# This is the end of the configuration file.
# If you like this plugin you can also try some of my other projects:
# https://www.spigotmc.org/resources/authors/unknownn.795423/

# Copyright © 2019 unknownn. All rights reserved. Do not repost this plugin on any website.
# No permissions are granted and all rights go to the authors of this work.
# If you think this plugin is modified in any way under any name and published on a suspicious 
# website or by an unauthorized person please contact unknownnk@protonmail.com. 
# This plugin should only be on SpigotMc (https://spigotmc.org), on my website and on my
# Github profile (https://github.com/unknownnk). No other websites are allowed to distribute it.
# Thank you for downloading this plugin. Hope you like it!```
