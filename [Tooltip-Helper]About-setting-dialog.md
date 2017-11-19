The image of the setting screen is as shown below  
Settings can be accessed by Slash Command **`/tth`**  
![Image of setting dialog](https://github.com/Toukibi/ToSAddon/blob/ForImage/TooltipHelper_Rebuild/img/setting_en.jpg)
## Language
Currently, you can choose from the following two items.  
* Japanese
* English

By default, the language is chosen according to the language setting in option screen.
## Collection (Default: ON)
If it is set to OFF, the list of collections to be used will not be displayed.
## Also show completed collections (Default: ON)
If it is OFF, the completed collection will not be displayed in the list.
## Recipe (Default: ON)
If it is OFF, the item manufacture list used will not be displayed。
## Display possession / required number (Default: ON)
When it is set to OFF, the number of item holding numbers disappears and only the item name is displayed.
## Drop ratio (Default: ON)
If it is set to OFF, the list of drop rates will not be displayed.  
Since JToS has dropped drop rate data, nothing is displayed even if it is turned on.
## Magnum Opus (Default: ON)
When it is set to OFF, Magnum Opus information will not be displayed.
## Always display the item placement : Transmuted From (Default: ON)<br>Always display the item placement : Transmutes Into (Default: OFF)
OFF: Item layout diagram will not be displayed unless you press Shift key.  
ON: Item layout diagram will be displayed without pressing Shift key.

|Displaying|Hidden|
|:---:|:---:|
|![Displaying item placement diagram](https://github.com/Toukibi/ToSAddon/blob/ForImage/TooltipHelper_Rebuild/img/opus_expanded_en.jpg)|![Hidden item placement diagram](https://github.com/Toukibi/ToSAddon/blob/ForImage/TooltipHelper_Rebuild/img/opus_folded_en.jpg)|

## Use external file (recipe_puzzle.xml) (Default: OFF)
This Tooltip Helper allows you to display the latest recipe information using external data so that the data does not stay old when Magnum Opus data is updated.  
By placing **`recipe_puzzle.xml`** in the following folder and checking to use the external file on the setting screen, the data will be switched automatically by loading when map / channel is moved.  
**``Destination folder : [ToS's root folder]\addons\tooltiphelper_toukibi\``**  
When data can be read without problems, a mark is displayed in the title part of the Magnum Opus information as shown below.

|Using internal data|Using external data|
|:---:|:---:|
|![Image of using internal data](https://github.com/Toukibi/ToSAddon/blob/ForImage/TooltipHelper_Rebuild/img/opus_expanded_en.jpg)|![Image of using external data](https://github.com/Toukibi/ToSAddon/blob/ForImage/TooltipHelper_Rebuild/img/opus_xmldata_en.jpg)|

Even if `recipe_puzzle.xml` is placed correctly, if this setting is OFF, information on Magnum Opus will be displayed based on the internal data.
## Obtained Count　(Default: ON)
If it is OFF, the number of item acquisition and necessary number of adventure diary will not be displayed.
## Recommended repair methods　(Default: ON)
If OFF, it will not show which is cheaper to repair with NPC and repair in repair stall.
## Basic repair price of repair stalls (Default: 200)
If you enter the repair stall repair unit price here, it will decide which one is cheaper to repair with NPC based on that and repair at a repair stall.  
I recommend entering the prices of frequently used repair stalls.