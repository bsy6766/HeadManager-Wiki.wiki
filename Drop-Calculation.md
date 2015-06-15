#DropRate Calculation
For dropping heads, many attributes like enchantments and potion effects change the droprate for each MHF heads.<br>
##DropRate equation
> Final droprate = ( (1 + (base_rate / 100)) + <br>
> 　　　　　　　　　　　( SUM(enchantment/potion bonus * enchantment/potion level / 100) <br>
> 　　　　　　　　　　　+ SUM(player buff bonus * buff level / 100) <br>
> 　　　　　　　　　　　+ SUM(monster debuff bonus * debuff level / 100) ) <br>
> 　　　　　　　　　　　* droprate<br>

***

##Example
###Scenario
Player, who has Strength 2 and speed 1 potion effect, killed a zombie, which has slowness 1 potion effect, with an awesome enchanted sword with Unbreaking 3, Sharpness 5 and Looting 2. <br>
In droprate.yml, these settings will be used.<br>
(All values for below settings are randomly chosen by me)<br>
`base_rate: 5`<br>
`unbreaking_bonus: 10.0`<br>
`sharpness_bonus: 5.0`<br>
`looting_bonus: 20.0`<br>
`slow: 1.0`<br>
`increase_damage: 2.0`<Br>
`speed: 1.0`<br>
`MHF_Zombie_droprate: 0.05`<br>

###Calculation
**Base Rate** = (1 + (base_rate / 100)) = (1 + (5 / 100)) = **1.05**<br><br>
**Unbreaking Bonus** =  (unbreaking_bonus * unbreaking level / 100) = (10.0 * 3 / 100) = **0.3**<br>
**Sharpness Bonus** = (sharpness_bonus * sharpness level / 100) = (5.0 * 5 / 100) = **0.25**<br>
**Looting Bonus** = (looting_bonus * looting level / 100) = (20.0 * 2 / 100) = **0.4**<br>
**Total Enchantment Bonus** = Unbreaking Bonus + Sharpness Bonus + Looting Bonus = 0.3 + 0.25 + 0.4 = **0.95**<br><br>
**Slow Bonus** = (slow * slow level / 100) = (1.0 * 1 / 100) = **0.01**<br>
**Total Target Debuff Bonus** = Slow Bonus = **0.01**<br><br>
**Strength Bonus** = (increase_damage * strength level / 100) = (2.0 * 2 / 100) = **0.04**<br>
**Swiftness Bonus** = (speed * speed level / 100) = (1.0 * 1 / 100) = **0.01**<br>
**Total Player Buff Bonus** = Strength Bonus + Swiftness Bonus = **0.05**<br><br>
**Total Bonus** = Enchantment Bonus + Target Debuff Bonus + Player Buff Bonus = 0.95 + 0.01 + 0.04 = **1.0**<br>
**Final Bonus Rate** = Base Rate + Bonus Rate = 1.05 + 1.0 = **2.05**<br><br>
**Final zombie's droprate** = Final Bonus Rate * MHF_Zombie_droprate = 2.05 * 0.05 = **0.1025**<br>

####Droprate raised 
**0.05** -> **0.1025**<br>
If zombie's droprate was 10, then it would be raised to 20.5. <br>

####What's the deal with 0.05 to 0.1025?
Theoretically, zombies will have twice higher chance to drop their heads. <Br>
0.05 and 0.1025 doesn't look like a huge change, but it will feel like zombie drop twice as many heads than killing without bonuses. 