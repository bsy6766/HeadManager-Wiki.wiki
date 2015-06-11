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

##Is caching same from skin change?
Yes it's safe from skin change(including heads in gui shop). This is because, as I said above, the head uses existing texture data, which will never be updated unless you run command to update it. 

##I spawned head with /give command and skin got changed? wtf?
If you spawn head with using /give command with just the skullowner as the argument, it will request profile data to Mojang's session server using skullowner's name and download the profile data to display skin. Minecraft caches that profile data for future use and it's not permanent. When cache gets removed, it will request the profile data again and skin will change if that player changed the skin.

##Player skin doesn't show up in GUI shop. Why?
It's because you are not using cache and your IP address got blocked by Mojang's session server due to multiple requests for multiple same players from multiple plugins. HeadManager will dynamically request profile data for each player to generate heads if there is no cached data. If other plugins try to download same profile data with HeadManager, Mojang will block your server IP address. 

##Getting blocked? What do you mean by blocking? (updated 6/10/2015)
Mojang's session server had really low usage rate for profile data. When you or one of your plugin requests profile data from their session server, they will use your IP address as an ID and lock it for 60 seconds to the player profile you requested (to prevent potential attack and spams). 

##I'd waited for 60 seconds but still not showing head skins. What's going on?
Your plugins are keep trying to request same players' profile data over and over.

##How does your heads in GUI shop is safe from skin change?
All heads in gui shop, excluding players if not cached, are cached in plugin file. It has unique UUID and reliable texture data to be safe from skin change. This works same with player heads if you use cache. 

##Where can I generate heads!?
Visit [here](http://heads.freshcoal.com/) to generate heads. (Awesome site for head lovers!)