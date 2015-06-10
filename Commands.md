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

##/hmreload:
**Description**: Reload HeadManager plugin. <br>
**Permission**: headmanager.hmreload (**OP-only**)<br>
    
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

##/hmNumbering [
        description: print current numbering
    hmResetNumbering:
        description: reset all numbering to 0
    hmDroprate:
        description: see droprate
    hmSearch:
        description: search head
    hmRefreshCache:
        description: refresh cache file by filling missing data
    hmResetCache:
        description: reset cache file