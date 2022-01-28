# NEW FEATURE | Twitch Bot Intergration
 **NOTE:** _This feature is under development and can be temperamental with features changing._

## Current Features
There are currently the following features:
* Subscriber Chat Mode = Message the channel when the subscriber only chat mode has been activated.
* Follow only Mode = Message the channel when the follower only chat mode has been activated.
* Slow Mode = Message the channel when the slow chat mode has been activated.
* Raided! = Message the channel and thanking the raider for the raided viewers.
* Message Filtering = Removes all known badwords from the twitch channel, this is the same list as the Discord Bot :)

## Current Commands:
There are a few commands added:
* `?dice` = Rolls a number between 1 and 6.
* `?discord` = Shows the discord invite link, and how many users on the discord.
* `hello` = Welcomes the user and returns with a hello.
* `?join` = Force joins all known channels in the database.
* `?ping` = Pings the Bot.
* `?help` = Displays all commands.
* `!lurk` = Lets the person know that they are lurking: `manumission247 is now lurking!,` then any added message in the dashboard.
* `!unlurk` = Welcome back's the user from lurking.

## Current Moderator Commands:
* `?followonly <off/time>` = Sets follower only mode.
* `?subonly <off/on>` = Sets Subsrciber only mode.
* `?slow <off/time>` = Sets Slow Mode only mode.
* `?clearchat` = Clears the current chat

## Configuring the Bot
Visit the [Dashboard](http://modmanager.manumission247.co.uk:38455/) _Login > Dashboard > Twitch Bot_.
**Reminder:** You must enable the feature for the options to become active._

* Twitch Channel = You then need to add your twitch channel name, DO NOT ENTER the full url, just the channel name.
* Invite Code = Enter the invite code to make the !discord command show your invite code and how many users on the server.
* Moderation Filter = Enables/Disables the Swear word filter on the twitch chat.
* Twitch Lurk Message = Appends this message to the users lurk command.

Once you have setup the bot, go to your [https://www.twitch.tv/modmanagerbot](The ModManagerBot Twitch Channel Chatroom) and type `?join yourchannelname`

More configuration options are being added.