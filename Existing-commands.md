Check `Pages` section on the right for more detailed explanation for each command

## Legend:
- `{}` - 'replace with id', for example: `{channelId}` should be replaced with something like `717824008636334130`. [How can I find User ID/Channel ID/Guild ID?](https://github.com/andretkachenko/nexus-bot/wiki/How-can-I-find-User-ID-Channel-ID-Guild-ID%3F).  
- `[]` - choose one option, for example: `[0/1]` means you need to type either `0` or `1`. Check the commands help page for the option descriptions.  
- `@{}` - mention user/role, for example: `@Wumpus` `@Lumpus`.  

## List of available configuration commands
* `sudo write` - repeat a message that was written by the user. Can be used to send a system message to the channel.  
* `sudo ignore [0/1] {channelId}` - ignore/handle voice channel with the specified id when checking for linked text channel.  
* `sudo skip [0/1] @{user/role}` - skip/change visibility settings for specific user/role. Supports multiple mentions.  
* `sudo preserve [0/1] {channelId}` - set linked text channel to save messages after the last user left the voice channel.  
* `sudo map [0/1] {voiceChannelId} {textChannelId}` - map voice and text channels together.  

## Informational commands
* To get a detailed explanation of any command, write help with the name of a command. For example: `sudo help write`.  
* `help channelId` - explanation how to find `channelId`/`guildId`  
* `help whoops` - notes in case of bot's malfunctioning.  