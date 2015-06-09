#Commands
##/headshop
**Description**: Opens head GUI Shop's front page<br>
**Alias**: /headgui<br>
**Permission**: headmanager.headshop<br>

##/buyhead
Description: Opens head GUI Shop's purchase page<br>
Permission: headmanager.buyhead<br>

##/buyhead [head name] [amount]
Description: Purchase head(s) via command. [head name] must match the heads that are available in shop. [amount] must be a number greater than 0.<br>
Example usage: /buyhead Computer 2<br>
Example result: Purchase 2 Computer heads.<br>
Permission: headmanager.buyheadcommand<br>

sellhead:
        description: sell head on your hand by command
    hmreload:
        description: reload config
    hmrestore:
        description: recover corrupted head
    hmrename:
        description: rename head's name in player's hand
    hmimgtohead:
        description: create head from img url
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