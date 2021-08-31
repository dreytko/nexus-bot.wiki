**_Danger zone! High risk to shoot your own leg. Use at your own discretion_** 

Map the Voice Channel and the Text Channel together.  
            
If not forced, the bot will post a warning in case:  
- `voiceChannel` or `textChannel` are invalid (no matching channel found);  
- The Voice Channel already has a Text Channel mapped to it;  
- The Text Channel has already been mapped to a Voice Channel;  

If forced, the bot will override existing mapping, but will also post warnings for each mapping that had to be deleted/edited.  

_**Requires user to have admin/owner rights or permissions to manage channels and roles.**_  