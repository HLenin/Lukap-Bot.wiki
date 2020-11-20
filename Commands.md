This is a summary of all Lukap's commands. Before you start checking out all of the commands, here are some things you need to know:
- Arguments surrounded by **`<>` are required**, arguments surrounded by **`[]` are optional**, and **`|` means "or"**.
- **Do not include `<>`, `[]`, nor `|`** when running commands.
- **`member` can either be a bot or a user account**, while **`user` is just a user account**.
- **Mention or Input an ID if an argument is asking you for either a `role`, `channel`, `user`, or `member`**.

	+ If an argument has `Name` at the end, then it's asking for a name of 'that' certain thing you want to provide. For example, `roleName` is only asking for a name of a certain role, so meaning you will input `Update Ping` if there is a role with the name `Update Ping` that you want to provide for that argument.

	+ If an argument has `ID` at the end, then it's asking for the ID of 'that' certain thing you want to provide. For example, `guildID` is only asking for a server's ID, so meaning you will input `703455306272735313` if the ID of the server that you want to provide is `703455306272735313`.

	+ If an argument has `@` at the start, then it's asking you to ping/mention a `role` or a `member`/`user`, but `#` at the start is the same thing but only for channels.

<hr>

## 📜 • General Commands


### `,,about`

Shows information about Lukap, including its invite links, creation information, friend servers, some of its features, and a few statistics.

### `,,ping`

Checks Lukap's latency.

### `roleinfo <role>`

Shows information about the provided role.

### `serverinfo`

Shows information about the server this command is used in.

### `memberinfo [member]`

Shows information about the provided member. If no member is provided, it will show information about you.

<hr>

## 🔎 • Search Commands


### `,,google <text>`

Searches and gets 4 search results from Google. NSFW searches are ONLY allowed in NSFW channels!

### `,,youtube <text>`

Searches and gets 4 search results from Youtube. NSFW searches are ONLY allowed in NSFW channels!

### `,,define <word>`

Gets definitions from Merriam-Webster's Dictionary.

### `,,urban <word|phrase>`

Gets slang and urban definitions from Urban Dictionary.

### `,,traslate <to> <text>`

Translates text from a different language into another different language.

### `,,weather <F or C> <place>`

Gets the weather of a place by its degree type (Fahrenheit/Celsius).

Examples:

```
,,weather F Manila
,,weather C san francisco
,,weather f tokyo
```

<hr>

## 🔨 • Moderation Commands


### `,,warn <user> [reason]`

Warns the provided user.

### `,,pardon <user> [number of warns] [reason]`

Removes several warns from the provided user. If the number of warns isn't provided, it will result in removing 1 warn.

### `,,mute <member> [reason]`

Gives the 'Muted' role to the provided member. If a reason is included, that reason is used in the audit log.

### `,,unmute <member> [reason]`

Removes the 'Muted' role from the provided member, if that member has the 'Muted' role in the first place. If a reason is included, that reason is used in the audit log.

### `,,kick <member> [reason]`

Kicks the provided member

### `,,ban <member> [reason]`

Bans the provided member out of the server. If a reason is included, that reason is used in the audit log.

### `,,softban <member> [reason]`

Bans and then immediately unbans the provided member. This is useful to simultaneously kick a user and clean all of their recent messages. If a reason is included, that reason is used in the audit log.

### `,,silentban <member> [reason]`

Similar to `,,ban` but no messages will be deleted. If a reason is included, that reason is used in the audit log.

### `,,unban <member> [reason]`

Unbans the provided member, if the member was banned in the first place. If a reason is included, that reason is used in the audit log.

## `,,purge <1-100>`

Deletes an amount (1-100) of messages in the current channel.

### `,,check <member> [reason]`

Checks how many warns the provided member has, as well as their current mute and/or ban status, if available.

<hr>

## ⚙ • Settings Commands

All of the commands below, except for `,,settings`, require the `MANAGE_SERVER` permission. See [Settings at Getting Started](https://github.com/HLenin/Lukap-Bot/wiki/Getting-Started#-settings) for a full instruction about setting up these commands.

### `,,settings`

Shows the settings of your server.

### `,,mutedrole <role>`

Sets the provided role as the 'Muted' role for the `mute` and `unmute` commands.

### `,,ticketrole <role>`

Sets the provided role as the 'Ticket Support' role for the [ticket commands](https://github.com/HLenin/Lukap-Bot/wiki/Commands#--ticket-commands).

### `,,ticketcategory <categoryID>`

Sets the provided category to which new ticket channels are placed.

### `,,ticketlog <channel>`

Sets the provided channel to which the creation of tickets, the closing of tickets, and the blocking of users from using tickets are logged.

### `,,suggestchannel <channel>`

Sets the provided channel to which suggestions are placed via the `,,suggest` command.

<hr>

## 🛠 • Tool Commands


### `,,announce <channel> <roleName|roleID> ; <message>`

Pings a role with an announcement in the specified channel. If the role is not mentionable, it will make it mentionable to send the message, and then make it unmentionable again.

Examples:

```
,,announce #updates UpdatesPing ; We aliens managed to take over!
,,anounce 767169281011875880 766574667287756821 ; THIS IS A BIG UPDATE GUYS!!
,,announce 767169281011875880 Bugs and Updates Ping ; Lukap is missing some commands!
```

### `,,dehoist <symbol>`

Modifies the nickname of any user using a symbol (such as `!`) to put their name at the top of the member list. By default, this will dehoist any member with names starting with `!`.

### `,,inviteprune <max uses>`

Deletes any invites with uses less than or equal to the provided number. By default, this will prune invites with 0 or 1 uses.

### `,,poll [channel] <question> ~ <choice 1> ; <choice 2> ; [choice 3 - 5]`

Starts a poll that is asking the provided question at the provided channel. Users can choose the choices by clicking a number reaction. There must be at least 2 choices, and 5 as the maximum. If a channel is not included, it will create the poll at the channel where you're going to run the command.

Examples:

```
,,poll 767169281011875880 Should I take over Earth? ~ Yes ; No thnx
,,poll #poll-of-the-day What should I eat? ~ Eggs n Bacon ; Dogs ; Human meat ; Soda bottles
```

### `,,suggest <suggestion>`

Similar to `,,poll` but only has the upvote (🔼) and downvote (🔽) emojis. It also has its own channel where suggestions spawn. This command is only enabled when a [Suggestion Channel](https://github.com/HLenin/Lukap-Bot/wiki/Getting-Started#suggestion-channel) is set.

### `,,shorten <link>`

Shortens the provided link by using the TinyUrl Shortener.

<hr>

## 🎫 • Ticket Commands

All of the commands below, except for `,,close` and `,,ticket`, requires the 'Ticket Support' role for you to be able to use them. See [Ticket Support Role](https://github.com/HLenin/Lukap-Bot/wiki/Getting-Started#ticket-support-role) to know more about it and how to set it up.


### `,,ticket <guildID> <message>`

Opens a new ticket or continues your existing ticket in a certain server. (DMs ONLY)

### `,,reply <message>`

Replies to an existing ticket at an existing ticket channel.

### `,,areply <message>`

Anonymously replies to an existing ticket at an existing ticket channel.

### `,,block <user> [reason]`

Blocks the provided user's ability to create tickets. If a reason is provided, that reason is used in the ticket log and will be sent to the provided user.

### `,,close [reason]`

Closes an existing ticket. This command must be used inside a ticket channel. You need the `MANAGE_CHANNELS` permission to be able to use this command. If a reason is provided, that reason will be used in the ticket log and sent to the user who created the ticket.