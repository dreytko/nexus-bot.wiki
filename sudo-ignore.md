### `sudo ignore [0/1] {channelId}`  
Start/stop ignoring voice channel/category with voice channels when checking for linked text channel.  
Used when there's no need for a linked text channel for the specific Voice Channel / Voice Channels inside a specific Category.  
\`1\` means start ignoring, \`0\` - stop ignoring and handle the Voice Channel as usual.  
Supports arguments chaining - you're allowed to use more than 1 Voice Channel ID / Category ID.  

_If the channelId is invalid, the bot will post a warning in the chat._  

Examples:  
* `sudo ignore 1 717824008636334130` - request to start ignoring the Voice Channel with the ID `717824008636334130`  
* `sudo ignore 0 717824008636334130` - request to remove the Voice Channel with the ID `717824008636334130` from Ignore List and handle it as usual  

_**Requires user to have admin/owner rights or permissions to manage channels and roles.**_  