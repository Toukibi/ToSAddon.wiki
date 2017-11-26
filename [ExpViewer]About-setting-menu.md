The image of the setting menu is as shown below.  
The setting menu appears when you right-click so good anywhere in the main screen.  
![Image of the setting menu](https://github.com/Toukibi/ToSAddon/blob/ForImage/ExpViewer_Ex/img/setting_en.jpg?raw=true)

## Reset Session
When selected, it clears all past buffer data and calculates new Experience/Hour information from there.
## Display Items (Default: All ON)
If it is set to OFF, that item will not be displayed.  
  
In addition, the amount of possession of silver is basically displayed in the column of **`Current / Required`**, but if you hide **`Current / Required`**, it is displayed in the column of **`%`**.
## Buffer Length (Default: 5 minutes)
This Experience Viewer calculates Experience/Hour information from the total acquired within a certain period of time, not from the total.  
Set the length of that **certain time**.  
As an author, I recommend you to set it to a certain short time (5 or 10 minutes). As a result, it becomes possible to make a view that "You can earn well with hunting in the last few minutes" or "The number of people has increased and the efficiency got worse".
  
Since the internal accumulated data is one hour worth, it can not be set larger than 60 minutes.  
  
**Caution**  
Although it becomes more accurate as it is longer, it will scan the sampled data accumulated every second (maximum scan amount is **1200/sec**), so **if you designate too long a time it may get heavy**. (In the case of the default 5 minutes the scan amount is **100/sec**)
## Use Auto Reset (Default: ON　Set time: 5 minutes)
I think that play may be interrupted by breaks or other errands during hunting.  
At that time, I think that display of Experience/Hour has been lowered so far and it was necessary to press the reset button and measure again.  
This function is to make the calculation not include the time which was interrupted based on the past data when the state with the acquisition experience value of zero continued for the set time or more.(To be precise, the experience value data up to the point when the experience value was finally acquired is deleted and it is not included in the calculation)  
This makes it possible to display the latest Experience/Hour information immediately without pressing the reset button after interruption.  
  
When setting to 3 minutes it will behave as follows.
* 15 minutes Interrupted:<br>**15 minutes you were suspended will be deleted.**
* If you break for 15 minutes and kill only 3 enemies and then suspend for another 5 minutes:<br>**Only the last 5 minutes will be deleted.**
* If you interrupted for 5 minutes and kill only one enemy and suspended for another 2 minutes:<br>**Because it has not reached 3 minutes, the auto reset function will not operate.**

Since the internal accumulated data is one hour worth, it can not be traced beyond that.
## Use metric prefix (Default: OFF)
As the level rises, the digits of the experience value increase, and the display gradually becomes longer horizontally. And have you experienced such a long display on the side like that?
When this setting is set to ON, the display space is shortened by using "k, M, G" for the three items **`Current / Required`**, **`Gain`**, and **`Exp/Hr`**. (See the figure below)  
  
OFF state (default)  
![設定OFFの場合のイメージ](https://github.com/Toukibi/ToSAddon/blob/ForImage/ExpViewer_Ex/img/topimage_ja.jpg?raw=true)  
ON state  
![設定ONの場合のイメージ](https://github.com/Toukibi/ToSAddon/blob/ForImage/ExpViewer_Ex/img/use_metric_prefix_ja.jpg?raw=true)  
Although there are slight differences in display values due to differences in shooting timing, they should be the same display.
## Lock position (Default: OFF)
If set to ON, it will not move even if dragging with the mouse.
