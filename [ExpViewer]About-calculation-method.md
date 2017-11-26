## First of all
In the old and new Experience Viewer, the calculation method of Experience/Hour is different.  
The original version of Experience Viewer calculates Experience/Hour from the total value, but my Experience Viewer calculates Experience/Hour from sampled data for a certain period of time.  
Therefore, the new Experience Viewer adopts the ring buffer method.

## What is a ring buffer method?
Please think of the face of the analog clock.  
<img src="https://github.com/Toukibi/ToSAddon/blob/ForImage/ExpViewer_Ex/img/7375.jpg" alt="Image of clock" width="200">  
Starting from 1 and going to 12 you can return to 1 and go round and round eternally.  
The data is basically a straight type, but what we thought of circle by connecting the beginning and the end of the data is called a ring buffer.  
  
In the new Experience Viewer, we created ring buffers with 1200 rooms separated every 3 seconds for 1 hour, and we store the amount of experience / silver amount acquired during that 3 seconds in each room.

## How to calculate Experience/Hour from ring buffer
When calculating Experience/Hour, visit the room set by the setting menu (5 minutes by standard) and sum the values saved in each room. And based on that, this add-on calculates Experience/Hour.

Although accuracy is inferior to the original version, it has the following advantages.

## Advantages and disadvantages
### **Advantages**
* **Strong in efficiency change on the way** <br>
I think that the amount by which enemies can be defeated will be changed by increasing or decreasing the number of people in the map. Because of the number of people, when you feel that you have not defeated enemies too much here for the last 10 minutes, you will see the following differences.
  * Old method: Since it also contains the previous data (eg 1 hour), Experience/Hour that is inefficient will not be known until we reset it again by pressing the reset button.
  * New method: Since it is calculated from the result of the last 5 minutes, you can see how much Experience/Hour has dropped. <br>
On the contrary, even when hunting efficiency rises and Experience/Hour has risen, you will be able to know the latest Experience/Hour without pushing the reset button as well.

* **Easy to add functions** <br>
It makes it easier to implement the fancy function of judging something by looking at past data such as the auto reset function.

### **Disadvantages**
* **Slightly lack accuracy** <br>
It depends on the length of the sample time and the sample interval setting, but it will inevitably give an error as compared with the total sum method.

* **There is a possibility that the operation becomes heavy.** <br>
  * Old method: Only one piece of total value data <br>
    It is simple and fast because it simply divides the total value by the elapsed time from the start of measurement.
  * New method: You have to circulate the room as many times as you are in the designated room and sum each piece of data. <br>
    100 rooms in 5 minutes setting, 1,200 rooms in 1 hour setting should be circulated every second and summed up, so it will be delayed compared with the old method.

## For good use
The **`Buffer Length`** setting corresponding to the length of time sampled can be set up to 60 minutes.
However, the longer it gets, the heavier the operation becomes. In addition, changes in the situation of hunting will also slow down tracking.  
Conversely, setting it too short, such as 1 minute or 30 seconds will result in inaccurate accuracy.  
  
Therefore, I recommend you set it to 5 or 10 minutes.  
And I hope that afterwards fine adjustments will be made in consultation with everyone's environment.