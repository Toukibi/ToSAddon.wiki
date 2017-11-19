The whole image looks like the figure below  
![whole image](https://github.com/Toukibi/ToSAddon/blob/ForImage/TooltipHelper_Rebuild/img/topimage_s_en.jpg)
## Obtained Count
Shows the required number of items in the journal and the current number of acquisitions.  
* **Obtained Count : 12/30**  

If the number of acquisitions exceeds the required number, the number part turns green.
## Cube Reroll Price  
Displays the amount required to reroll the cube item.  
* **Reroll Price : 500,000**  

## Recommended repair methods
NPC repair and repair stall repair and show which is cheaper.  
* Repair at : **Squire**  
  
For this price comparison, **correct results will not be displayed** unless you input the basic price of the repair stall in the setting screen. (Default value: 200 silver) 
## Collection information  
![Image of Collection part](https://github.com/Toukibi/ToSAddon/blob/ForImage/TooltipHelper_Rebuild/img/collection_en.jpg)  
The information of the collection is displayed in the following three ways.
* [Green] Completed Collection
* [White] Unfinished Collection
* [Ash] Collection not yet registered
## Item Production Information  
![Image of Item-production part](https://github.com/Toukibi/ToSAddon/blob/ForImage/TooltipHelper_Rebuild/img/recipe_ja.jpg)  
The item production information is displayed in the following two ways.
* [Item rank color] Those having a recipe letter
* [Ash] Those not having a recipe book

The order of rearrangement is three stages of existence of creation experience, item rank, and alphabetical order.  
In the original Tooltip Helper, when the creation experience was available, the icon of the finished product was displayed on the right side of the item name, but it was abolished due to grouping based on the creation experience.  
In addition, for items that have more items than the required number, the numbers will turn green.  
The existence of creation experience **is maintained even if the moon changes**. Please help with blank filling of adventure journal.
## Item drop ratio (IToS only at 2017/11/19)  
![Image of Item drop ratio part](https://github.com/Toukibi/ToSAddon/blob/ForImage/TooltipHelper_Rebuild/img/dropratio_en.jpg)  
Information on the item drop rate is displayed in the following four ways.
* [White] Normal monster
* [Red] Boss Monster
* [Ash] Normal monster that has not yet been punished
* [Light red] Boss monster that has not yet been punished

The order of sorting is in ascending order of drop rate if there is experience of censure, in order of decreasing enemy level when there is none. In the same rank order, it will be in alphabetical order.  
## Magnum Opus
Magnum Opus is separated from the source and destination of the item.
### Item conversion destination
Displays all matches on the item conversion destination.  
The required items to be displayed and their number are displayed only for the corresponding item.  
Also, by default the item placement is not displayed unless you press the Shift key. (It can be changed on setting screen)
### Item conversion source
It displays all the items required to create the corresponding item and its number.  
Also, by default, item placement is displayed without pressing Shift key. (Because it has the same behavior as the original version)  
It is also possible to change so that it is not displayed on the setting screen.
### Toggle display / non-display of item placement diagram
I think that it was switched ON / OFF of details by pressing Shift key with tooltip of equipment item. In Magnum Opus, you can switch display / non-display of item placement diagram by pressing Shift key in the same way.  
However, by displaying it, the size of the tool tip becomes large, and it can not respond to the fact that it protrudes from the screen at the present moment.  

|Displaying|Hidden|
|:---:|:---:|
|![Displaying item placement diagram](https://github.com/Toukibi/ToSAddon/blob/ForImage/TooltipHelper_Rebuild/img/opus_expanded_en.jpg)|![Hidden item placement diagram](https://github.com/Toukibi/ToSAddon/blob/ForImage/TooltipHelper_Rebuild/img/opus_folded_en.jpg)|

You can set whether to display always on the setting screen or by using the Shift key.
### About using external data (recipe_puzzle.xml)
This Tooltip Helper allows you to display the latest recipe information using external data so that the data does not stay old when Magnum Opus data is updated.  
By placing **`recipe_puzzle.xml`** in the following folder and checking to use the external file on the setting screen, the data will be switched automatically by loading when map / channel is moved.  
**``Destination folder : [ToS's root folder]\addons\tooltiphelper_toukibi\``**  
When data can be read without problems, a mark is displayed in the title part of the Magnum Opus information as shown below.

|Using internal data|Using external data|
|:---:|:---:|
|![Image of using internal data](https://github.com/Toukibi/ToSAddon/blob/ForImage/TooltipHelper_Rebuild/img/opus_expanded_en.jpg)|![Image of using external data](https://github.com/Toukibi/ToSAddon/blob/ForImage/TooltipHelper_Rebuild/img/opus_xmldata_en.jpg)|

I am planning to provide `recipe_puzzle.xml` on an irregular basis, but since it is not a game I am playing on the main, I recommend you to secure other means of getting it.