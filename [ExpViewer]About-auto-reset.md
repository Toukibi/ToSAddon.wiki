I think that play may be interrupted by breaks or other errands during hunting.  
At that time, I think that display of Experience/Hour has been lowered so far and it was necessary to press the reset button and measure again.  
This function is to make the calculation not include the time which was interrupted based on the past data when the state with the acquisition experience value of zero continued for the set time or more.(To be precise, the experience value data up to the point when the experience value was finally acquired is deleted and it is not included in the calculation)  
This makes it possible to display the latest Experience/Hour information immediately without pressing the reset button after interruption.  
  
When setting to 3 minutes it will behave as follows.
* 15 minutes Interrupted:<br>**15 minutes you were suspended will be deleted.**
* If you break for 15 minutes and kill only 3 enemies and then suspend for another 5 minutes:<br>**Only the last 5 minutes will be deleted.**
* If you interrupted for 5 minutes and kill only one enemy and suspended for another 2 minutes:<br>**Because it has not reached 3 minutes, the auto reset function will not operate.**

Since the internal accumulated data is one hour worth, it can not be traced beyond that.