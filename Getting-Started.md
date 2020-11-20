## 🛸 Read This First

Lukap is managed by a small body, do not abuse Lukap's features and/or stress out the manager/s.

## 🛸 Requirements

There are some light requirements for using Lukap. These requirements are in place to help save resources and for Lukap to not malfunction. Your server must meet all of the requirements below, or Lukap will automatically (or manually) leave your server.

+ **At least 5 or more human members** - What's the purpose of having bots in your server if your human members are so few? The server might just end up being a 'bot collection' server if that's the case, and 'bot collection' servers are a no-go, read the next requirement.
+ **More humans than bots** - Adding a lot of bots to a server just wastes resources and space; making 'bot collection' servers are generally frowned upon. No server should need more bots than humans.
+ **Decent knowledge of Discord and Discord bots and the ability to read the documentation** - Lukap's moderation features are made to be easy-to-use for moderators and admins, but only if they are willing to take time reading this wiki. Even if others ask for support at the [support server](https://discord.gg/MAevWVr), they will sometimes get redirected here into this wiki.
+ **No abusing of API** - We are merely borrowing other website's APIs for our search commands, so I want you to not overuse it. Even though the commands have cooldowns, I hope that you won't do any means of abusing/overusing the search commands and their APIs. This may result in banning from using the bot if not followed.
+ **Follow Discord's Terms of Service** - While not automatically detected, if a server is reported for ToS violations, Lukap may be manually removed from that server.

> ⚠ **Please read these requirements; Lukap may automatically (or manually) leave your server if it does not meet them!**

<hr>

## 🛸 Adding Lukap to your server

The first step is to make sure that Lukap is on your server! To add a bot to your server, you must have the **Manage Server** permission on the server. If you do, you can click this link to invite Lukap to your server:

**https://discord.com/oauth2/authorize?client_id=765373911952261120&permissions=2146958839&scope=bot**

> ⚠ **Please read the requirements above this section; Lukap may automatically (or manually) leave your server if it does not meet them!**


## 🛸 Check Lukap's permissions

To function correctly, Lukap needs proper permissions to accomplish certain tasks. The simplest way to achieve this is to give the 'Lukap' role the Administrator permission and drag it to the top (or near the top) of the role list.

> <img src='https://i.imgur.com/TU780J2.gif'> <img src='https://i.imgur.com/KD4WWJ3.png'> <img src='https://i.imgur.com/RZ66Eru.gif'>

<hr>

## 🛸 Settings

Run `,,settings` to see your server's settings. By the way, the symbol **`|` means "or"**.

### Logs

Lukap has various logs to keep track of different kinds of server activity. All commands for logs are found in the Settings commands, available via `,,help settings` or even better, the [Full Command Reference](https://github.com/HLenin/Lukap-Bot/wiki/Commands#ticketlog-channel).

### Muted Role

The 'Muted' role is a role that (usually) can be applied to a user to prevent them from sending messages, adding reactions, speaking, and connecting to voice channels. The 'Muted' role will be used for the `,,mute` and `,,unmute` commands.

+ Run `,,mutedrole @role|roleID` to set the provided role as the 'Muted' role.
+ Run `,,mutedrole setup` to create the 'Muted' role and set it up automatically. Once the setup is finished, you can customize it to your liking.
+ Run `,,mutedrole none` to disable the 'Muted' role.

If no 'Muted' role is set, the `,,mute` and `,,unmute` commands are disabled.

### Ticket Support Role

The 'Ticket Support' role is given to users that will be able to use all of the [ticket commands](https://github.com/HLenin/Lukap-Bot/wiki/Commands#--ticket-commands). The `,,ticket` and `,,close` commands does not require users to have the 'Ticket Support' role. The `,,ticket` command is used through DMs so nothing is required, but the `,,close` command requires the `MANAGE_CHANNELS` permission and not the 'Ticket Support' role.

+ Run `,,ticketrole @role|roleID` to set the provided role as the 'Ticket Support' role.
+ Run `,,ticketrole setup` to create the 'Ticket Support' role and set it up automatically. Once the setup is finished, you can customize it to your liking.
+ Run `,,ticketrole none` to disable the 'Ticket Support' role.

If no 'Ticket Support' role is set, all of the [ticket commands](https://github.com/HLenin/Lukap-Bot/wiki/Commands#--ticket-commands) are disabled.

### Ticket Category

The 'Ticket' category is where ticket channels are created and placed.

+ Run `,,ticketcategory categoryID` to set the provided category as the 'Ticket' category.
+ Run `,,ticketrole setup` to create the 'Ticket' category and set it up automatically. Once the setup is finished, you can customize it to your liking.
+ Run `,,ticketrole none` to disable the 'Ticket' category.

If no 'Ticket' category is set, all of the [ticket commands](https://github.com/HLenin/Lukap-Bot/wiki/Commands#--ticket-commands) are disabled.

### Suggestion Channel

The 'Suggestion' channel is where suggestions are placed via the `,,suggest` command.

+ Run `,,suggestchannel #channel|channelID` to set the provided channel as the 'Suggestion' channel.
+ Run `,,suggestchannel setup` to create the 'Suggestion' channel and set it up automatically. Once the setup is finished, you can customize it to your liking.
+ Run `,,suggestchannel none` to disable the 'Suggestion' channel.

If no 'Suggestion' channel is set, the `,,suggest` command is disabled.