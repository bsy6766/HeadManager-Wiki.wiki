#Shop Customization
##Minecraft Inventory Position Number
Number starts from **0** and increases from **left to right** and **top to bottom**. <br>
![](https://github.com/bsy6766/HeadManager-Wiki/blob/master/images/headmanager_inventory_indices.png)<br>
There will be options to change position number for some items. <br>
Node name that ends with '_index' will have only **one** position number and name that ends with '_indices' can have multiple numbers divided by **comma and one space character**.<br>
To use all number from 0 to 53(fill all), simply use '54' instead of listing all 54 numbers.<br>
To empty, simply use '-1'. <br>

##GUI Inventory Creation Order
Empty GUI inventory -> Fill filler items -> Fill border items -> Add content items -> Add browsing items

##Item Material
You can find item material name [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)<br>

##Item Color
You can find item color name [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/DyeColor.html)<br>

##Inventory Names
Inventory name can not be more than 32 characters.<br>
For tab pages, %TABNAME will be replaced with 'tab_name' node in shop.yml. 

##Front page
![](https://github.com/bsy6766/HeadManager-Wiki/blob/master/images/headmanager_front_page.png)<br>
**Command**: /headshop<br>
**Permission**: headmanager.headshop<br>

####(1) Front page GUI Name<br>
**Type**: Name<br>
**Available Option**: Name Change<br>
`front_page_name: "Head Shop"`<br>
`(Name can't be more than 32 characters)`

####(2) Border Item<br>
**Type**: Border item<br>
**Available Option**: Enable/Disable, Item Change, Color Change, Position Change<br>
`enable_border: true`<br>
`border_icon_material: STAINED_GLASS_PANE`<br>
`border_icon_color: BLACK`<br>
`border_icon_indices: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 17, 18, 26, 27, 35, 36, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53`<br>
`(These are default value for border line)`

####(3) Filler Item<br>
**Type**: Filler item<br>
**Available Option**: Enable/Disable, Item Change, Color Change, Position Change<br>
`enable_filler: true`<br>
`filler_icon_material: STAINED_GLASS_PANE`<br>
`filler_icon_color: GRAY`<br>
`filler_icon_indices: 54`<br>
`(54 means to fill all slots in inventory. If you want to empty, simply set to -1)`

####(4) Close Button<br>
**Type**: Browsing item<br>
**Available Option**: Enable/Disable, Item Change, Color Change, Position Change<br>
`enable_close_button: true`<br>
`close_button_icon_material: STAINED_GLASS_PANE`<br>
`close_button_icon_color: RED`<br>
`close_button_icon_index: 8`<br>

####(5) Version Button<br>
**Type**: Browsing item<br>
**Available Option**: Enable/Disable, Item Change, Color Change, Position Change<br>
`enable_version_button: true`<br>
`version_button_icon_material: STAINED_GLASS_PANE`<br>
`version_button_icon_color: LIGHT_BLUE`<br>
`version_button_icon_index: 53`<br>

####(6) Purchase/Buy Page Button<br>
**Type**: Browsing item<br>
**Available Option**: Enable/Disable, Item Change, Color Change, Position Change<br>
**Permission**: headmanager.buyhead<br>
`enable_purchase_shop_icon: true`<br>
`purchase_shop_icon_material: EMERALD`<br>
`purchase_shop_icon_color: WHITE`<br>
`purchase_shop_icon_index: 21`<br>

####(7) Return/Sell Page Button<br>
**Type**: Browsing item<br>
**Available Option**: Enable/Disable, Item Change, Color Change, Position Change<br>
**Permission**: headmanager.sellhead<br>
`enable_return_shop_icon: true`<br>
`return_shop_icon_material: PAPER`<br>
`return_shop_icon_color: WHITE`<br>
`return_shop_icon_index: 23`<br>

#####Border, Filler, Close Button, Version Button will be applied through all pages in GUI shop

***

##Purchase/Buy Page
![](https://github.com/bsy6766/HeadManager-Wiki/blob/master/images/headmanager_purchase_page.png)<br>
**Command**: /buyhead<br>
**Permission**: headmanager.buyhead<br>

####(1) Purchase/Buy Page GUI Name<br>
**Type**: Name<br>
**Available Option**: Name Change<br>
`purchase_page_name: "Purchase Shop"`<br>
`(Name can't be more than 32 characters)`

####(2) Heads Tab Icons
**Type**: Browsing item<br>
**Available Option**: Name Change, Position Change<br>
Icon name will be made as 'tab_name' + 'postfix'.<br>
Example) Food tab icon's name will be "'tab_name.Food' + 'tab_name.postfix'", which is "Food Heads" by default setting.<br>
##### Name Change
`tab_name:`<br>
`　　　postfix: "Heads"`<br>
`　　　Food: "Food"`<br>
`　　　Device: "Device"`<br>
`　　　Misc: "Misc"`<br>
`　　　Alphabet: "Alphabet"`<br>
`　　　Interior: "Interior"`<br>
`　　　Color: "Color"`<br>
`　　　Block: "Block"`<br>
`　　　Mob: "Mobs"`<br>
`　　　Game: "Game"`<br>
`　　　Character: "Chracter"`<br>
`　　　Pokemon: "Pokemon"`<br>
`　　　Easter: "Easter"`<br>
`　　　MHF: "MHF"`<br>
`　　　OnlinePlayer: "Players(ONLINE)"`<br>
`　　　OfflinePlayer: "Players(OFFLINE/ALL)"`<br>
`　　　ViewAll: "View all %TOTALCOUNT"`<br>
`('tab_name.ViewAll' node's %TOTALCOUNT format will be replaced with total number of heads available.)`<br>
<br>
##### Position Change
`Food_icon_index: 10`<br>
`Devices_icon_index: 11`<br>
`Misc_icon_index: 12`<br>
`Alphabet_icon_index: 13`<br>
`Interior_icon_index: 19`<br>
`Color_icon_index: 20`<br>
`Block_icon_index: 21`<br>
`Mob_icon_index: 22`<br>
`Game_icon_index: 28`<br>
`Character_icon_index: 29`<br>
`Pokemon_icon_index: 30`<br>
`Easter_icon_index: 31`<br>
`MHF_icon_index: 37`<br>
`Online_Player_icon_index: 38`<br>
`Offline_Player_icon_index: 39`<br>
<br>
##### Enable/Disable (Doesn't hide icon for current build)
`purchase:`<br>
`　　enable:`<br>
`　　　　food: true`<br>
`　　　　device: true`<br>
`　　　　misc: true`<br>
`　　　　alphabet: true`<br>
`　　　　interior: true`<br>
`　　　　color: true`<br>
`　　　　block: true`<br>
`　　　　mob: true`<br>
`　　　　game: true`<br>
`　　　　character: true`<br>
`　　　　pokemon: true`<br>
`　　　　easter: true`<br>
`　　　　mhf: true`<br>
`　　　　onlineplayer: true`<br>
`　　　　offlineplayer: true`<br>
`　　　　viewall: true`<br>
`return:`<br>
`　　enable:`<br>
`　　　　custom: true`<br>
`　　　　mhf: false`<br>
`　　　　player: false`<br>
<br>

####(3) View All Tab Icon
**Type**: Browsing item<br>
**Available Option**: Item Change, Color Change, Position Change, Name Change(See #2)<br>
`view_all_icon_material: BOOK`<br>
`view_all_icon_color: WHITE`<br>
`view_all_icon_position: 43`<br>

***

## Tab Page
![](https://github.com/bsy6766/HeadManager-Wiki/blob/master/images/headmanager_tab_page_3.png)<br>
![](https://github.com/bsy6766/HeadManager-Wiki/blob/master/images/headmanager_tab_page_4.png)<br>
**Command**: N/A<br>
**Permission**: N/A<br>

####(1) Tab Page GUI Name<br>
**Type**: Name<br>
**Available Option**: Name Change<br>
`tab_page_name: "%TABNAME Tab"`<br>
`(%TABNAME format will be replaced with tab names in #2. For "View All" tab, format "%TOTALCOUNT" will be ignored)`<br>

####(2) Content Poistion
**Type**: Browsing item<br>
**Available Option**: Position Change<br>
`content_indices: Inner`<br>
`(content_indices: All) #Preset option`<br>
`(content_indices: 10, 12, 14, 16) #Position number option. Can be one or more.`<br>
##### Presets
There are 2 presets for content_indices.<br>
Inner, as default, will fill heads inside the border boundary excluding last line of GUI inventory.(As you see on screenshot above)<br>
All, as an option, will fill heads including border boundary, excluding last line of GUI inventory.(As you see on second screenshot above)<br>

####(3, 4, 5) Browsing Button
**Type**: Browsing item<br>
**Available Option**: Name Change, Position Change<br>
##### Position Change
`to_menu_index: 49`<br>
`to_first_page_index: 45`<br>
`to_prev_page_index: 46`<br>
`to_next_page_index: 52`<br>
`to_last_page_index: 53`<br>
##### Name Change
`to_menu_iconName: "To Menu"`<br>
`to_first_page_iconName: "To First Page"`<br>
`to_last_page_iconName: "To Last Page"`<br>
`to_next_page_iconName: "To Next Page"`<br>
`to_prev_page_iconName: "To Prev Page"`<br>

***

## Tab Page 2
#### This screenshot is optional 