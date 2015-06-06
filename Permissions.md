#Permissions & Commands & Usages
These are exact same as what you see on plugin page at Spigot website but with a bit more info.

***

##OP-only
###headmanager.hmreload
Reloads plugin.<br>
Usable command: /hmreload


###headmanager.hmResetNumbering
Reset all numbering to 0
Usable command: /hmresetnumbering

###headmanager.hmRefreshCache
Refreshes cache. Add new player's data in skinCache.yml
Usable command: /hmrefreshcache

###headmanager.hmResetCache
Hard resets cache. It will delete skinCache.yml and creates new one. 
Usable command: /hmresetcache

***

##False by default (Add to use)
###headmanager.headshop
Give player permission to open a shop.
Usable command: /headshop

###headmanager.buyhead
Give player permission to purchase/buy heads.
Usable action: Open purchase shop by clicking Emerald in head shop.

###headmanager.sellhead
Give player permission to return/sell heads.
Usable action: Open return shop by clicking Paper in head shop.

###headmanager.buyheadcommand
Give player permission to purchase/buy heads by command.
Usable command: /buyhead [headname] [amount]
Command example: /buyhead Cheese 1

###headmanager.sellheadcommand
Give player permission to return/sell head by command.
Usable command: (While holding head item) /sellhead [amount]
Command example: /sellhead 2

###headmanager.hmrestore
Give player permission to restore heads. 
Related plugin: Multi-verse & Multi-inv
Usable command: /hmrestore

###headmanager.hmrename:
Give player permission to rename heads.
Usable command: /hmrename

###headmanager.hmnumbering:
Give player permission to see specific head's current numbering.
Usable command: /hmnumbering [headname]
Command example: /hmnumbering MHF_Cow

###headmanager.hmimgtohead
Give player permission to generate head by using texture url.
Usable command: /hmimgtohead [headname, spaced by underline] [texture url]

###headmanager.hmdroprate:
Give player permission to look up specific head's droprate.
Usable command: /hmdroprate [headname]
Command example: /hmdroprate Cow, /hmdroprate MHF_Cow

###headmanager.hmsearch
Give player permission to search heads. Result will display head name and corresponding tab name up to max 20 heads.
Usable command: /hmsearch [keyword]
Command example: /hmsearch computer