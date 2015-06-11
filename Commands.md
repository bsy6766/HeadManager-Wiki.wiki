#Commands
##/headshop
**Description**: Opens head GUI Shop's front page<br>
**Alias**: /headgui<br>
**Permission**: headmanager.headshop<br>

##/buyhead
**Description**: Opens head GUI Shop's purchase/buy page<br>
**Permission**: headmanager.buyhead<br>

##/buyhead [head name] [amount]
**Description**: Purchase/Buy head(s) via command. [head name] must match the heads that are available in shop. [amount] must be an integer number greater than 0.<br>
**Example usage**: /buyhead Computer 2<br>
**Example result**: Purchase/Buy 2 Computer heads.<br>
**Permission**: headmanager.buyheadcommand<br>

##/sellhead
**Description**: Opens head GUI shop's return/sell page<br>
**Permission**: headmanager.sellhead<br>    

##/sellhead [amount]
**Description**: Return/Sell head(s) that player are holding it on hand via command. [amount] muse be an integer number greater than 0.<br>
**Example usage**: /sellhead 3<br>
**Example result**: Return/Sell 3 heads that player is holding it on hand.<br>
**Permission**: headmanager.sellheadcommand<br>
    
##/hmrestore
**Description**: Restore heads that are corrupted by Multi-inv plugin.<br>
**Permission**: headmanager.hmrestore<br>
**Related plugin**: Multiverse, Multi-Inv<br>

##/hmrename [new name]
**Description**: Rename the head(s) that player are holding it on hand.<br>
**Example usage**: /hmrename I want to change head name to this
**Example result**: Changes head that player is holding on to 'I want to change head name to this'
**Permission**: headmanager.hmrename<br>

##/hmimgtohead [texture url] [amount] [head name]
**Description**: Create [amount] of head(s) by using texture url. I personally recommend to use Imgur for texture url. <br>
**Example URL**: [link](http://i.imgur.com/2HnF0LZ.png). This texture is uploaded by me(author) and I'll keep it as example. Try and test it out with this URL!<br>
**Example usage**: /hmimgtohead http://i.imgur.com/2HnF0LZ.png 3 Pink Portal Cube<br>
**Example result**: Creates 3 heads using the imgur image URL with name 'Pink Portal Cube'<br>
**Permission**: headmanager.hmimgtohead<br>

##/hmNumbering
**Description**: Print out first page of current numbering for MHF and players(if exist) head.<br>
**Permission**: headmanager.hmnumbering<br>

##/hmNumbering [page number]
**Description**: Print out the specific page of current numbering for MHF and players(if exist) head.<br>
**Permission**: headmanager.hmnumbering<br>
**Example usage**: /hmnumbering 1<br>
**Example result**: Print out numbering page 1.<br>

##/hmNumbering [head name(Case sensitive)]
**Description**: Print out the specific head name's current numbering.<br>
**Permission**: headmanager.hmnumbering<br>
**Example usage**: /hmnumbering MHF_Cow<br>
**Example result**: Print out MHF_Cow's numbering.<br>

##/hmDroprate [head name(Case sensitive)]
**Description**: Print out current droprate for specific head. See droprate.yml file for names.<br>
**Permission**: headmanager.hmdroprate<br>
**Example usage**: /hmdroprate MHF_Cow, /hmdroprate Cow<br>
**Example result**: Print out MHF_Cow's current droprate.<br>

##/hmSearch [keyword]
**Description**: Query all available heads in GUI shop(excluding MHF, Online Player, Offline Player) with keyword and prints out the head name with corresponding tab name. Search result will print maximum to 20 entries. <br>
**Permission**: headmanager.hmsearch<br>
**Example usage**: /hmsearch computer<br>
**Example result**: Prints out heads that have 'computer' in their name with corresponding tab name. <br>

#OP-only commands

##/hmreload:
**Description**: Reload HeadManager plugin. <br>
**Permission**: headmanager.hmreload (**OP-only**)<br>

##/hmInitCache
**Description**: Initialize cache for player heads. All valid cached data will be saved in skinCache.yml. This command will be processed asynchronously(Doesn't freeze server). Running this command will result 60 seconds cooldown to these three commands(/hminitcache, /hmresetcache, /hmrefreshcache) and block opening GUI shop or using other commands that uses cache for protection. Running this command multiple times will skip existing cache and add new cache that are missing.(See Caching page for detail) <br>
**Permission**: headmanager.hminitcache (**OP-only**)<br>

##/hmRefreshCache
**Description**: Refresh and update existing player's cache in skinCache.yml. This will simply compare current cached texture value and current texture value in Mojang's session server and update if there's any change on it. This command will be processed asynchronously(Doesn't freeze server). Running this command will result 60 seconds cooldown to these three commands(/hminitcache, /hmresetcache, /hmrefreshcache) and block opening GUI shop or using other commands that uses cache for protection.(See Caching page for detail) <br>
**Permission**: headmanager.hmrefreshcache (**OP-only**)<br>

##/hmResetCache
**Description**: Permanently delete existing skinCache.yml file and generate default file, including MHF head's cache. Running this command will result 60 seconds cooldown to these three commands(/hminitcache, /hmresetcache, /hmrefreshcache) and block opening GUI shop or using other commands that uses cache for protection.(See Caching page for detail) <br>
**Permission**: headmanager.hmresetcache (**OP-only**)<br>

##/hmResetNumbering:
**Description**: Reset all numbering to 0. 
**Permission**: headmanager.hmresetnumbering (**OP-only**)<br>