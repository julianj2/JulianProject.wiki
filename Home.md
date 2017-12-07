Welcome to the JulianProject wiki!

**Introduction**     
Our project was a simplified version of a space invaders game. We had two spaceships, one on the top of the screen and one on the bottom. We represented these with red and purple rectangles. Both the top and bottom spaceship should move from side to side. Each spaceship has the ability to shoot bullets at each other; however, the bullets only travel in the vertical direction. The goal of the game is to stay alive and avoid the enemy's fire. Each spaceship has three lives, after which the game's over.



**Design**
Designing the game was a lot easier said than done. Essentially, there were 3 major task that needed to be completed in order for our game to be functional. First off, we had to set up the VGA (Video Graphics Array). To do so, we had to construct some VHDL files along with a corresponding schematic. The VGA's resolution, along with it's specific timing information, was the most important piece of information needed to start out. Most VGA's have a frequency of 60 Hz, which is the ideal frequency for any animation to run smoothly. In the VHDL code, each refresh entails a horizontal and vertical scanner. We had to create counters for both directions. The horizontal counter counts each pixel in a row and once it reaches the end, it retraces back to the beginning of the next row. The vertical counter counts each row until it reaches the bottom and then it too retrace back to the first pixel of the first row. The schematic involves blocks that represent the certain VHDL file's inputs and outputs that ultimately display the red, green, and blue colors to the VGA. The next main task was figuring out how to create images such as our spaceships/rectangles. In order to do so, we specified certain coordinates in the x and the y as boundaries. Depending on the position of each of the objects, the area outside the boundary should be one color and the inside the boundary could be another. Making the objects move was very difficult. It depended on the internal clock and the coordinates of the monitor. We used buttons to signal movement. The last major part of the project was making it look presentable. This included color schemes, adding a divider between the two spaceships, and adding a scoreboard.


**Contributions**

_Jack Julian_ : VGA display and animation- once we found a good starting code for our VGA, I implemented it into Quartus and drew the initial display. I focused a lot of my efforts after this on writing code to get the ships to move side to side.
logic - I have the most coding experience out of my group, so I helped my partners troubleshoot where there were unaccountable errors in the whole project.
Github - I set up the Github account, and we each did our portion for the Github Wiki.

_Nik Desai_ : VGA schematic- my role was mainly to get the project rolling by setting up the VGA. I had to fiddle with the the blocks and their values to include into the schematic.
I was involved in the Github Wiki as well, writing the Design.
 
_Jeron Heil_ : VGA schematic- worked on setting up the block diagrams to help set up the VGA.
logic - troubleshooted and helped keep our code going when our group got stuck
Presentation of our Game - I was primarily in charge of editing the code to make the game look better as well as keep track of the score.


**Known Issues**(issues, possible solutions)
Our biggest issue with this project was getting movement from our ships. Once we finally figured out how to use the buttons, we realized we were going to need to debounce them to get them to work properly. The best solution would have been to debounce the buttons by altering some code from online and then citing it. Also, because we spent so much failed time trying to get the ships moving side to side, we failed to complete much of the details of the project, such as the states to signal when the game was over and when it was restarting. Another problem we had was we used two separate VHDL files and attempted to write to the inputs and outputs of both of them. DE2 pins that were assigned to the secondary VHDL file only functioned around 50% of the time. An easy fix, knowing how difficult it is to connect files in VHDL, would be to just put all the code in one file, and then all the outputs should display properly.

**Intellectual Property** (IP, merits)
The "hw_image_generator" file was largely scrapped and reassembled to be in a format useful to us. Also, we altered the values in "vga_controller" to match our monitor. For the block file, we reconfigured the other files and updated the blocks. We then updated what the inputs and outputs for each block pointed to.


**Conclusion**
Overall, this project was very challenging and we should have worked from the ground up lot more rather than just trying to jump into it. I feel now that we're done working on it, even though we were partly unsuccessful, I have a much better idea of designing digital systems than I did previously, and I could probably re-implement everything we've done and improve upon it very easily. This project definitely taught us a lot about how working as a team is in the workforce, but mainly it showed us the tiny details engineers have to fiddle with every day and how to deal with those details and issues in a calm, productive manner.

**References**
https://eewiki.net/pages/viewpage.action?pageId=15925278



