### `preserve [0/1] {channelId}`

Enable/disable clearance of the Text Channel after the last User has left the associated Voice Channel.  
* `1` means that messages should not be deleted once the Voice Channel is empty,  
* `0` means delete all unpinned messages after the last User has left the Voice Channel (`0` is the default option for each Text Channel the bot creates).  

_The pinned messages will remain in all Nexus-handled Text Channels with both options._  
Supports arguments chaining - you're allowed to use more than 1 Voice Channel ID.  
Note: You need to use **Voice Channel ID**, not **mapped Text Channel ID**.

Examples:  
`sudo preserve 1 717824008636334130` - request to keep messages in the Text Channel that is mapped to a Voice Channel  with the ID `717824008636334130`  
`sudo preserve 0 717824008636334130` - request to resume message deletion in the Text Channel that is mapped to a Voice Channel  with the ID `717824008636334130`
            
_**Requires user to have admin/owner rights or permissions to manage channels and roles.**_  