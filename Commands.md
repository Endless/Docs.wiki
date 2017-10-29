## Argument type:
<\> Required [] Optional

## Bot
***
### e!about
**Description:** Info about the bot.

### e!donate
**Description:** Info about donations.

### e!invite
**Description:** Shows the bot invite.

### e!ping
**Description:** Pong!

### e!stats
**Description:** Shows the stats of the bot.

## Bot Administrator
***
### e!bash
**Description:** Executes a bash commmand.  
**Permission:** `BOT_OWNER`  
**Arguments:** <command\>

### e!bot
**Description:** Controls the status, game, optimized the bot and other useful things.  
**Permission:** `BOT_OWNER`  
**Subcommands:**  
* `e!bot game [game]` - Sets the Game of the bot. Execute the command without args to clear the game.  
* `e!bot optimize` - Runs a `System.gc()` and frees up the RAM usage.  
* `e!bot status <`[`OnlineStatus`](http://home.dv8tion.net:8080/job/JDA/javadoc/net/dv8tion/jda/core/OnlineStatus.html)`>` - Sets the Online Status fo the bot.  
* `e!bot updategame` - Updates the default game. `(Type <prefix>help | Version X.X.X | On X Guilds | X Users | X Channels)`  

### e!eval
**Description:** Executes Groovy code.  
**Permission:** `BOT_OWNER`  
**Arguments:** <code\>

### e!ignoreuser
**Description:** Adds, removes or displays the list with ignored users.    
**Permission:** `BOT_OWNER`
**Subcommands:**  
* `e!ignoreuser add <User ID>` - Adds a user ID to the blacklisted users list.  
* `e!ignoreuser remove <User ID>` - Removes a user ID from the blacklisted users list.  
* `e!ignoreuser list` - Displays blacklisted users.  
* `e!ignoreuser check <User ID>` - Checks if a user ID is blacklisted.  

### e!shutdown
**Description:** Turns off the bot.  
**Permission:** `BOT_OWNER`

## Moderation
***

### e!ban
**Description:** Bans the specified user and sends a DM to the user with the reason. Also logs to the Modlog if enabled.  
**Permission:** `BAN_MEMBERS`  
**Arguments:** <@user|ID|nickname|username\> for [reason]

### e!clear
**Description:** Clears the specified range of message using the specified parameters.  
**Permission:** `MANAGE_MESSAGES`  
**Arguments:** Pinned messages are ignored.  
**You can following parameters, the order doesn't matters:**  
-`<numberOfPosts>`: Number of post to clean, min. 2 and max. 1000.  
-`bots`: Clears messages by bots.  
-`embeds`: Clears messages with embeds.  
-`links: Clears messages which contains links.  
-`images: Clears messages with images.  
-`<@user|ID>: Clears messages sent by the specified user.  
-`"text": Clears messages with the text specified in quotes.  
-\``\regex \``\: Clears messages that match the specified regex.

### e!kick
**Description:** Kicks the specified user and sends a DM to the user with the reason. Also logs to the Modlog if enabled.  
**Permission:** `KICK_MEMBERS`  
**Arguments:** <@user|ID|nickname|username\> for [reason]

### e!hackban
**Description:** Bans the specified User ID. Also logs to the Modlog if enabled.  
**Permission:** `BAN_MEMBERS`  
**Arguments:** <User ID\> for [reason]

### e!softban
**Description:** Bans the specified user, clears 24 hours of messages, unbans, and sends a DM to the user with the reason. Also logs to the Modlog if enabled.  
**Permission:** `BAN_MEMBERS`  
**Arguments:** <@user|ID|nickname|username\> for [reason]

### e!unban
**Description:** Unbans the specified user. Also logs to the Modlog if enabled.  
**Permission:** `BAN_MEMBERS`  
**Arguments:** <@user|ID|nickname|username\> for [reason]

## Tools
***

### e!avatar
**Description:** Displays the avatar of the specified user.    
**Arguments:** <@user|ID|nickname|username\>

### e!config
**Description:** Bans the specified user and sends a DM to the user with the reason. Also logs to the Modlog if enabled.  
**Arguments:** leave arguments empty to see the configured channels.  
**Permission:** `MANAGE_SERVER`  
**Subcommands:**  
* `e!config modlog <#channel|ID|name|NONE>` - Sets the Modlog for this Guild.  
* `e!config serverlog <#channel|ID|name|NONE>` - Sets the Serverlog for this Guild.  
* `e!config welcome <#channel|ID|name|NONE>` - Sets the Welcome channel, where the [configured message](https://github.com/ArtutoGamer/Endless/wiki/Commands#ewelcome) will be sent.

### e!discordbans
**Description:** Checks if the specified user is registered on Discord Bans.    
**Arguments:** <@user|ID|nickname|username\>

### e!guild
**Description:** Shows info about the current Guild. 

### e!lookup
**Description:** Retrieves info about an User, a Invite or a Guild.  
**Arguments:** <User ID|Invite URL|Invite code|Guild ID\>

### e!avatar
**Description:** Displays the avatar of the specified user.  
**Arguments:** <@user|ID|nickname|username\>

### e!roleinfo
**Description:** Displays info about the specified role.  
**Arguments:** <@role|ID|name\>

### e!user
**Description:** Shows info about the specified User.  
**Arguments:** <@user|ID|nickname|username\>

### e!welcome
**Description:** Changes or shows the welcome message.  
**Arguments:** Leave arguments empty to see the welcome message.  
**Permission:** `MANAGE_SERVER`  
**Subcommands:**  
* `e!welcome change <message>` - Changes the welcome message of the current Guild.

## Fun
***

### e!cat
**Description:** Displays a cute kitty.

### e!choose
**Description:** Chooses between the given options.  
**Arguments:** <option 1\> <option 2\> ..

### e!dog
**Description:** Displays a cute pupper.

### e!giphy
**Description:** Searches a gif on Giphy using the specified serarch terms.  
**Arguments:** [keyword]  Leave arguments empty to get a trending GIF.  
**Subcommands:**  
* `e!giphy random <keyword>` - Gets a random GIF.

### e!say
**Description:** Say something!  
**Arguments:** <text>

## Utilities
***

### e!google
**Description:** Search something on Google!  
**Arguments:** [num] <query>

### e!translate
**Description:** Translate something into another language.  
**Arguments:** <target language> <text>  
:warning: ***NOT WORKING CURRENTLY*** :warning: 