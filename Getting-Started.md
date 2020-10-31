## 🛸 Read This First

Lukap is managed by a small body, do not abuse Lukap's features and/or stress out the manager/s. Read and obey the light requirements first below.


## 🛸 Requirements

There are some light requirements for using Lukap. These requirements are in place to help save resources and for Lukap to not malfunction. Your server must meet all of the requirements below, or Lukap will automatically (or manually) leave your server.

+ **At least 5 or more human members** - What's the purpose of having bots in your server if your human members are so few? The server might just end up being a 'bot collection' server if that's the case, and 'bot collection' servers are a no-go, read the next requirement.

+ **More humans than bots** - Adding a lot of bots to a server just wastes resources and space; making 'bot collection' servers are generally frowned upon. No server should need more bots than humans.

+ **Decent knowledge of Discord and Discord bots and the ability to read documentation** - Lukap's moderation features are made to be easy-to-use for moderators and admins, but only if they are willing to take time reading this wiki. Even if others ask for support at the [support server](https://discord.gg/MAevWVr), they will sometimes get redirected here into this wiki.

+ **No abusing of API** - We are merely borrowing other website's APIs for our search commands; even though we have cooldowns, I hope that you won't do any means of abusing/overusing the search commands and their APIs. This may result in banning from using the bot if not followed.

+ **Follow Discord's Terms of Service** - While not automatically detected, if a server is reported for ToS violations, Lukap may be manually removed from that server.

> ⚠ **Please read these requirements; Lukap may automatically (or manually) leave your server if it does not meet them!**


## 🛸 Adding Lukap to your server

The first step is to make sure that Lukap is on your server! To add a bot to your server, you must have the **Manage Server** permission on the server. If you do, you can click this link to invite Lukap to your server:

[**https://discord.com/oauth2/authorize?client_id=765373911952261120&permissions=2146958839&scope=bot**](https://discord.com/oauth2/authorize?client_id=765373911952261120&permissions=2146958839&scope=bot)

> ⚠ **Please read the requirements above this section; Lukap may automatically (or manually) leave your server if it does not meet them!**


## 🛸 Check Lukap's permissions

To function correctly, Lukap needs proper permissions to accomplish certain tasks. The simplest way to achieve this is to give the 'Lukap' role the Administrator permission and drag it to the top (or near the top) of the role list.

> <img src='https://media.discordapp.net/attachments/771766428197060628/771767534369505290/GIF_For_Wiki_2.gif'><img src='https://media.discordapp.net/attachments/771766428197060628/771770526032986132/unknown.png'> <img src='https://media.discordapp.net/attachments/771766428197060628/771767700959002634/GIF_For_Wiki_1.gif'>


## 🛸 Settings

This section is all about setting the bot up for moderation.

### Moderator role

The **Moderator Role** is a role that allows a user with the said role to use all of the Moderation commands. The full list of Moderation commands is available at the **Moderation Commands** section via `,,help`.

+ Run `,,modrole @role|Rolename|roleID` or `,,modrole add @role|Rolename|roleID` to set a Moderator role that has been already made.

+ Run `,,modrole setup` to create a new Moderator role and set it up automatically. Once the setup is finished, you can customize it to your liking.

+ Run `,,modrole none` to disable the Moderator role.

If no Moderator role is set, Moderation commands can only be run if the user has sufficient permissions natively (they would only be able to kick someone with Lukap if and only if they could kick them via the Discord client as well).

### Muted Role

The Muted role is a role that (usually) can be applied to a user to prevent them from sending messages, adding reactions, speaking, and connecting to voice channels. The Muted role will be used for the command `,,mute`.

+ Run `,,mutedrole @role|Rolename|roleID` or `,,mutedrole add @role|Rolename|roleID` to set Muted role that has been already made.

+ Run `,,mutedrole setup` to create a new Muted role and set it up automatically. Once the setup is finished, you can customize it to your liking.

+ Run `,,mutedrole none` to disable the Muted role.

If no Muted role is set, you will never be able to use the `,,mute` command.

Seems like De Ja Vu isn't it?