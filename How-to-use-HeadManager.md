#How to use HeadManager
Before you read this tutorial, I highly recommend you to read all other wiki pages first, especially commands and permissions. <br>
Basically commands are basically all what you can do with this plugin. <br>
Since commands are pretty much straight forward(explained with example usage on command page), I'm not going to go over those again.<br>
In this page, I'll focus on what you can do with this plugin and explain features<br>

##How to open GUI shop
Simply type **/headshop** or **/headgui**.<br>

##How to open Purchase/Buy shop page or Return/Sell shop page
From the front page, click Emerald(default) to open Purchase shop, Paper(default) to open Return shop.<br>
Or, type **/buyhead** or **/sellhead** to open it via command.<br>
These actions requires `headmanager.buyhead` or `headmanager.sellhead` permission.<br>

##How to browse head from Purchase page
Click head item that you want to browse. <br>
Or click book item to browse all heads that are available in GUI shop.<br>

##How to browse heads from specific tab(Food, device, etc) pages
At the bottom line of top inventory, you will see several gray head items with black arrow marked. <br>
With those buttons, you can browse through pages for that tab. <br>
To purchase heads, click it. <br>

##How to return/sell head
On return shop page, you will see two button. Paper, by default, is updating price button and the emerald, by default as well, is transaction button.<br>
And by default again, you will see black stained glass pane on border and red stained glass pane on top right corner as closing button like other pages you saw before.<br>
You will notice that inner side doesn't have any items in it. That area is where you place your heads to sell.<br>
Some heads can be disabled to be sold, so make sure you enable to sell if you want(beware of gold farming though!).<br>
After you finishing placing heads to sell, click paper item to calculate total cost to get refund. <br>
You will see the price on emerald item. <br>
If you are ready to sell, click emerald to confirm.<br>

##Dropping head
HeadManager manages head drops in your server. Getting a head from killing a living entity, breaking blocks like pumpkin, crafting chests, and more...how awesome is that?<br>
To manage head drops, you can change droprate or completely disable it on droprate.yml.<br>
###How to obtain heads
####Killing
Kill living entity, both hostile and neutral, to get head. Well enchanted tools and weapons have high chance of dropping heads.<br>
####Breaking
Break various block to get heads. Some heads are only bounded to specific blocks. For instance, MHF_Pumpkin head will only drop from pumpkin block.<br>
####Consuming
Consuming food have chance to drop heads. Apple and Cake applies to here.<br>
####Crafting
Crafting chest will have chance to drop chest head. <br>

###Enchantments bonus on drop
All enchantments that affects killing and breaking have bonus to droprate. You can see the amount of bonuse for each enchantments and droprate equation in droprate.yml. <br>

##Numbering
If you enable numbering, plugin will count the number of heads dropped through out the world. <br>
The number will be added in either name of head or lore. You can change this in config.yml.<br>

##Present Box
Sometimes, breaking sold blocks will drop MHF_present heads. Player will be able to right click the present head box and open it for a little treat or gift from server.<br>
You can set this feature in droprate.yml.<br>

##Banking
You can set single account as a banker. If you use bank feature, banker will receive money from players when they purchase heads and pay back to players when they returns it. Banker must be valid player in server to make it work. If you set wrong player name, I don't know what will happen. it depends on what economy plugin you use. For Essentials, it will create new player data with wrong name and stack money in that player.<br>