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

##Front page
![](https://github.com/bsy6766/HeadManager-Wiki/blob/master/images/headmanager_front_page.png)<br>
**Command**: /headshop<br>
(1) Front page GUI Name<br>
**Type**: Name<br>
**Option**: Name Change<br>
front_page_name: "Head Shop"<br>

(2) Border Item<br>
**Type**: Border item<br>
**Option**: Item Change, Color Change, Position Change<br>
enable_border: true<br>
border_icon_material: STAINED_GLASS_PANE<br>
border_icon_color: BLACK<br>
border_icon_indices: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 17, 18, 26, 27, 35, 36, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53<br>
# These are default value for border line

(3) Filler Item<br>
**Type**: Filler item<br>
**Option**: Item Change, Color Change, Position Change<br>
enable_filler: true<br>
filler_icon_material: STAINED_GLASS_PANE<br>
filler_icon_color: GRAY<br>
filler_icon_indices: 54<br>
# 54 means to fill all slots in inventory. If you want to empty, simply set to -1.

(4) Close Button<br>
**Type**: Browsing item<br>
**Option**: Item Change, Color Change, Position Change<br>