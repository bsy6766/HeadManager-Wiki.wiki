#Permissions
These are exact same as what you see on plugin page at Spigot website but with a bit more info with commands and usages.

***

##OP-only
###headmanager.hmreload
Reloads plugin.<br>
Usable command: /hmreload

###headmanager.hmResetNumbering
Reset all numbering to 0.<br>
Usable command: /hmresetnumbering

###headmanager.hmInitCache
Give Op permission to initialize Cache.<br>
Usable command: /hminitcache (see command page for detail usage)

###headmanager.hmRefreshCache
Give Op permission to refresh Cache.<br>
Usable command: /hmrefreshcache (see command page for detail usage)

###headmanager.hmResetCache
Give Op permission to reset Cache as default values(including MHF head caches) <br>
Usable command: /hmresetcache (see command page for detail usage)

***

##False by default (Add to use)
###headmanager.headshop
Give player permission to open a shop.<br>
Usable command: /headshop

###headmanager.buyhead
Give player permission to purchase/buy heads.<br>
Usable action: Open purchase shop by clicking Emerald in head shop.

###headmanager.sellhead
Give player permission to return/sell heads.<br>
Usable action: Open return shop by clicking Paper in head shop.

###headmanager.buyheadcommand
Give player permission to purchase/buy heads by command.<br>
Usable command: /buyhead [headname] [amount]<br>
Command example: /buyhead Cheese 1

###headmanager.sellheadcommand
Give player permission to return/sell head by command.<br>
Usable command: (While holding head item) /sellhead [amount]<br>
Command example: /sellhead 2

###headmanager.hmrestore
Give player permission to restore heads. <br>
Related plugin: Multi-verse & Multi-inv<br>
Usable command: /hmrestore

###headmanager.hmrename:
Give player permission to rename heads.<br>
Usable command: /hmrename

###headmanager.hmnumbering:
Give player permission to see specific head's current numbering.<br>
Usable command: /hmnumbering [headname]<br>
Command example: /hmnumbering MHF_Cow

###headmanager.hmimgtohead
Give player permission to generate head by using texture url.<br>
Usable command: /hmimgtohead [headname, spaced by underline] [texture url]

###headmanager.hmdroprate:
Give player permission to look up specific head's droprate.<br>
Usable command: /hmdroprate [headname]<br>
Command example: /hmdroprate Cow, /hmdroprate MHF_Cow

###headmanager.hmsearch
Give player permission to search heads. Result will display head name and corresponding tab name up to max 20 heads.<br>
Usable command: /hmsearch [keyword]<br>
Command example: /hmsearch computer