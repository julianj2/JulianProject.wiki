Welcome to the JulianProject wiki!

**Introduction**     
Our project was a simplified version of a space invaders game. We had two spaceships, one on the top of the screen and one on the bottom. We represented these with red and purple rectangles. Both the top and bottom spaceship should move from side to side. Each spaceship has the ability to shoot bullets at each other; however, the bullets only travel in the vertical direction. The goal of the game is to stay alive and avoid the enemy's fire. Each spaceship has three lives, after which the game's over.



**Design**
Designing the game was a lot easier said than done. Essentially, there were 3 major task that needed to be completed in order for our dream game to become a reality! First off, we had to set up the VGA (Video Graphics Array). This refers to the monitor that the game would be displayed on. To do so, we had to construct some VHDL files along with a corresponding schematic. The VGA's resolution, along with it's specific timing information, was the most important piece of information needed to start out. The monitor is made up of tiny little pixels that are sorted into rows and columns. Most VGA's have a frequency of 60 Hz, which is the ideal frequency for any animation to run smoothly. Actually, the monitor refreshes its images 60 times per second, an amazingly fast phenomenon! Through the VHDL code, each refresh entails a horizontal and vertical scanner. We had to create counters for both directions. The horizontal counter counts each pixel in a row and once it reaches the end, it retraces back to the beginning of the next row. The vertical counter counts each row until it reaches the bottom and then it too retrace back to the first pixel of the first row. And then it does it all again, over and over. The schematic involves blocks that represent the certain VHDL code files and the inputs and outputs that ultimately end up with specific red, green, and blue values to display images. Speaking of images, there are 8 main colors that can be represented by the combination of 0's and 1's for each red, green, blue. The next main task was figuring out how to create images such as our spaceships/rectangles. In order to do so, we specified certain coordinates in the x (whatever pixel in whatever row) and the y (whatever row) as boundaries. Depending on the scenario, outside the boundary could be one color and the inside of the boundary could be another. Making the objects move was very difficult. It depended a lot on the internal clock and the coordinates of the monitor. We used buttons to signal movement. The last major part of the project was making it look presentable. This included color schemes, adding a divider between the two spaceships, adding a scoreboard, and more.


**Contributions**

_Jack Julian_ : VGA display and animation- once we found a good starting code for our VGA, I implemented it into Quartus and drew the initial display. I focused a lot of my efforts after this on writing code to get the ships to move side to side.
logic - I have the most coding experience out of my group, so I helped my partners troubleshoot where there were unaccountable errors in the whole project.
Github - I set up the Github account, and we each did our portion for the Github Wiki.

_Nik Desai_ : VGA schematic- my role was mainly to get the project rolling by setting up the VGA. I had to fiddle with the the blocks and their values to include into the schematic.
I was involved in the Github Wiki as well.
 
_Jeron Heil_ : VGA schematic- worked on setting up the block diagrams to help set up the VGA.
logic - troubleshooted and helped keep our code going when our group got stuck
Presentation of our Game - I was primarily in charge of editing the code to make the game look better as well as keep track of the score.


**Known Issues**(issues, possible solutions)
Our biggest issue with this project was getting movement from our ships. Once we finally figured out how to use the buttons, we realized we were going to need to debounce them to get them to work properly. The best solution would have been to debounce the buttons by altering some code from online and then citing it. Also, because we spent so much failed time trying to get the ships moving side to side, we failed to complete much of the details of the project, such as the states to signal when the game was over and when it was restarting.

**Intellectual Property** (IP, merits)
The "hw_image_generator" file was largely scrapped and reassembled to be in a format useful to us. Also, we altered the values in "vga_controller" to match our monitor. For the block file, we reconfigured the other files and updated the blocks. We then updated what the inputs and outputs for each block pointed to.


**Conclusion**
Overall, this project was very challenging and we should have worked from the ground up lot more rather than just trying to jump into it. I feel now that we're done working on it, even though we were partly unsuccessful, I have a much better idea of designing digital systems than I did previously, and I could probably re-implement everything we've done and improve upon it very easily. This project definitely taught us a lot about how working as a team is in the workforce, but mainly it showed us the tiny details engineers have to fiddle with every day and how to deal with those details and issues in a calm, productive manner.

**References**
https://eewiki.net/pages/viewpage.action?pageId=15925278



