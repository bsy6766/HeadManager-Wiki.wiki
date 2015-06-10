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
**Description**: Return/Sell head(s) that player are holding it on hand via command. [amount] muse be an integer number greater than 0. 
**Example usage**: /sellhead 3<br>
**Example result**: Return/Sell 3 heads that player is holding it on hand.

##/hmreload:
**Description**: Reload HeadManager plugin. 
**Permission**: headmanager.hmreload (**OP-only**)
    
##/hmrestore:
**Description**: Restore heads that are corrupted by Multi-inv plugin.
**Permission**: headmanager.hmrestore
**Related plugin**: Multiverse, Multi-Inv

##/hmrename:
**Description**: Rename the head(s) that player are holding it on hand.
**Permission**: headmanager.hmrename

##/hmimgtohead:
**Description**: Create 
    hmNumbering:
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