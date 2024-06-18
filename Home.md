# Welcome to the [nexus-bot](https://github.com/andretkachenko/nexus-bot) wiki!
This is the main page of the wiki  
Navigate to any interesting page using the navigation bar on the right.  
I'll do my best to keep the Wiki up-to-date and filled with the details.  
In case you think there's something unclear or could benefit from more explanation - feel free to raise an issue with your description or just explain your idea there, maybe I will find it a good point and will expand on it.   
Any help and suggestion is appreciated.  
Hope you enjoy using the bot!  
Have a good day 💔

# Bot Description  
Discord has separation into text and voice channels, with no option to make combined.  
The purpose of this bot is to create a text channel, which is visible only to those who are connected to the linked voice channel.  
Each time the last user leaves the voice channel, all non-pinned messages in the linked text channel will be deleted.  

## Want to use at your server?
[![Invite bot to your server](https://i.imgur.com/MgQZMpT.jpg)](https://discord.com/oauth2/authorize?client_id=709876107213537351&permissions=268692496&scope=bot)

You can also [self-host](https://github.com/andretkachenko/nexus-bot/wiki/How-to-host-it-youself) it.  
The Discord might not let you add the bot to your server using the link. Please read [here](https://github.com/andretkachenko/nexus-bot/wiki/Can't-add-bot-to-my-server) for details.  

## How to use
You don't need to set up anything - once you join a voice channel (excluding inactive channel), a new category with the linked text channel will be created.  
Each time user joins/leaves the voice channel, he will get/lose rights to see the linked text channel.  
Feel free to rename/move categories and text channels as you wish - it will not affect the bot.
When the last user leaves the voice channel, messages in the linked text channel will be deleted (excluding pinned messages).