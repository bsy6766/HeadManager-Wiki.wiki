#pricing (Economy feature)
##How to enable pricing
To enable pricing, simply set "using_vault" in config.yml to true. **You will need Vault plugin to use price feature.**<br>

##How to set price
There are two type of price you can set. Purchasing price and returning price.<br>
If you see price.yml, you will see list of tab name and some child nodes with.<br>
Those tab names are responsible for each tab in GUI shop.<br>
Food node is responsible for Food type heads, Device node is responsible for Device heads, etc. <br>

In those nodes, you will see two child nodes. `purchase:` node and `return:` node.<br>
Those two nodes are responsible for purchase price and return price for parent node.<br>
You will notice that `Drop` node and `HeadFromImgUrl` node doesn't have `purchase` node as child.<br>
This is, obviously, because dropped heads and and heads generated from /hmimgtohead command doesn't have way to purchase it. <br>

Anyway, `purchase` node and `return` node has two child nodes as well. <br>
`basePrice` node is a node that you can set the base price for corresponding tab's heads.<br>
If you set `Food.purchase.baseprice` to 1000, all heads in Food tab can be purchased with 1000 dollar, gold, silver, whatever your server's currency is. <br>
`variable` node is where you can set price for specific heads. <br>
If you set `Food.return.basePrice` to 1000 and `Food.return.variable.Nutella` to 500, Nutella head's return price will be 1500.<br>
`variable` node can have negative value but final price won't go below 0.<br>
If you see the examples I made for each tab nodes, you will notice how things work easily.<br>