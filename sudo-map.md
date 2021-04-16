### `sudo map [0/1] {voiceChannelId} {textChannelId}`

**_Danger zone! High risk to shoot your own leg. Use at your own discretion_** 

Map the Voice Channel and the Text Channel together.  
`1` means to override existing mappings, `0` - throw an error if mappings already exist.  
`1` is a _'force'_ option, which will override every clashing mapping.  
            
If not forced, the bot will post a warning in case:  
- `voiceChannelId` or `textChannelId` are invalid (no matching channel found);  
- The Voice Channel already has a Text Channel mapped to it;  
- The Text Channel has already been mapped to a Voice Channel;  

If forced, the bot will override existing mapping, but will also post warnings for each mapping that had to be deleted/edited.  

_**Requires user to have admin/owner rights or permissions to manage channels and roles.**_  