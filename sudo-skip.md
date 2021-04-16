### `sudo skip [0/1] @{user/role}`  

Add/remove user/role to the Skip List.  
The bot will not change visibility settings for the users/roles, which are in Skip List.  
Used when there's no need for a linked text channel for the specific Voice Channel.  
* `1` to add the Skip List, 
* `0` to remove.  

Supports arguments chaining - you're allowed to use more than 1 user/role.  

_If an error happens when processing a user/role, the bot will post a warning in the chat._  

Examples: 
* `sudo skip 1 @Wumpus @Moderator @Lumpus` - request to add Users`Wumpus`, `Lumpus` and Role  `Moderator` to the Skip List 
* `sudo skip 0 @Wumpus @Moderator @Lumpus` - request to remove Users `Wumpus`, `Lumpus` and Role `Moderator`  from the Skip List

_**Requires user to have admin/owner rights or permissions to manage channels and roles.**_  