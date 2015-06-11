#Caching
##Related Commands
**/hmInitCache, /hmResetCache, /hmRefreshCache**<br>

***

##What are we caching?
Caching in HeadManager will cache player's profile data. Profile data includes player's name, UUID, texture value(head skin in this case), and more.

##What's the benefit of caching?
Cached profile data will be used to create heads for MHF heads and player heads in GUI shop. Using cached data will increase the speed of displaying each player and MHF head skin in game. 

##Why do we cache profile data?
Because Mojang limits the rate of data request from their session server by once per minute for same IP address and same player. If data are cached, we don't have to worry about this rate limit and getting failed to download profile data.

##Why do we fail to get profile data?
It's because multiple plugins in your server tries to get same player's profile data at the same time. Only the plugin that request data from session server first will get the data and rest of em will fail. 

##What happen if we fail to get profile data?
Your head item, head block, NPC, skin and all that uses profile data will fail to show its skin. 

##Why caching work?
If head items or head blocks already have UUID(optional) and texture value(Required), it doesn't request profile data from Mojang's session server and use what it has. 
