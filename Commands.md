This is a summary of all Lukap's commands. Before you start checking out all of the commands, here are some notes for you to know:
- Arguments surrounded by **`<>` are required**, arguments surrounded by **`[]` are optional**, and **`|` means "or"**.
- **Do not include `<>`, `[]`, nor `|`** when running commands.
- A **`user` is a normal human account**, while a **`member` can either be a bot or a user account**.
- An argument needs/wants you to **mention or input an ID if it's asking you for either a `role`, `channel`, `channel category`, `user`, or `member`**.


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

### `,,weather <f|c> <town|city>`

Gets the weather of a town or city by its degree type (Fahrenheit/Celsius).



## 🔨 • Moderation Commands


### `,,warn <user> [reason]`

Warns a user that did bad things.

### `,,warndel <user> [number of warns] [reason]`

Removes a number (1 is the default) of warns from a user.

### `,,mute <member> [reason]`

Mutes a member. This command will not work if a muted role isn't set up, click [here](https://github.com/HLenin/Lukap-Bot/wiki/Getting-Started#muted-role) to know how to set up a muted role.

### `,,unmute <member> [reason]`

Unmutes a muted member. This command will not work if a muted role isn't set up, click [here](https://github.com/HLenin/Lukap-Bot/wiki/Getting-Started#muted-role) to know how to set up a muted role.

### `,,kick <member> [reason]`

Kicks a member out of the server.

### `,,softban <member> [reason]`

Bans and immidiately unbans a member to make a decent kick command that deletes the target's previous messages.

### `,,ban <member> [reason]`

IP Bans a member out of the server.

### `,,unban <member> [reason]`

Unbans a banned member.



## ⚙ • Settings Commands


### `,,settings`

Shows the settings of your server.

### `,,mutedrole <role>`

Setups the muted role for the `mute` and `unmute` command.

### `,,ticketrole <role>`

Setups the ticket role. Users that has the ticket role will be able to manage tickets.

### `,,ticketcategory <channel category>`

This is where the new ticket channels are placed.

### `,,ticketlog <channel>`

Logs the creation and the closing of tickets.