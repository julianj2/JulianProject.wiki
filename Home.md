Welcome to the JulianProject wiki!

**Introduction**     
Our project was a simplified version of a space invaders game. We had two spaceships, one on the top of the screen and one on the bottom. We represented these with red and blue rectangles. Both the top and bottom spaceship can move from side to side. Each spaceship has the ability to shoot bullets at each other; however, the bullets only travel in the vertical direction. The goal of the game is to stay alive and avoid the enemy's fire. Each spaceship has three lives before it's GAME OVER!!! What a hectic, intergalactic battle!



**Design**
Designing the game was a lot easier said than done. Essentially, there were 3 major task that needed to be completed in order for our dream game to become a reality! First off, we had to set up the VGA (Video Graphics Array). This refers to the monitor that the game would be displayed on. To do so, we had to construct some VHDL files along with a corresponding schematic. The VGA's resolution, along with it's specific timing information, was the most important piece of information needed to start out. The monitor is made up of tiny little pixels that are sorted into rows and columns. Most VGA's have a frequency of 60 Hz, which is the ideal frequency for any animation to run smoothly. Actually, the monitor refreshes its images 60 times per second, an amazingly fast phenomenon! Through the VHDL code, each refresh entails a horizontal and vertical scanner. We had to create counters for both directions. The horizontal counter counts each pixel in a row and once it reaches the end, it retraces back to the beginning of the next row. The vertical counter counts each row until it reaches the bottom and then it too retrace back to the first pixel of the first row. And then it does it all again, over and over. The schematic involves blocks that represent the certain VHDL code files and the inputs and outputs that ultimately end up with specific red, green, and blue values to display images. Speaking of images, there are 8 main colors that can be represented by the combination of 0's and 1's for each red, green, blue. The next main task was figuring out how to create images such as our spaceships/rectangles. In order to do so, we specified certain coordinates in the x (whatever pixel in whatever row) and the y (whatever row) as boundaries. Depending on the scenario, outside the boundary could be one color and the inside of the boundary could be another. Making the objects move was very difficult. It depended a lot on the internal clock and the coordinates of the monitor. We used buttons to signal movement. The last major part of the project was making it look presentable. This included color schemes, adding a divider between the two spaceships, adding a scoreboard, and more.


**Contributions**

_Jack Julian_ : VGA animation - once the spaceships were displayed, I focused a lot of my efforts on writing code to get them to move to the right and left as well as shoot the bullet.
 logic - I have the most coding experience out of my group, so I helped my partners troubleshoot where there were unaccountable errors.
Github - All three of us each did a little bit for the Github Wiki

_Nik Desai_ : VGA display - my role was mainly to get the project rolling by setting up the VGA. I had to fiddle with the vga controller, a little bit of the image generator, and creating the blocks to include into the schematic.
I was involved in the Github Wiki as well.
 
_Jeron Heil_ : VGA schematic- worked on setting up the block diagrams to help set up the VGA.
logic - troubleshooted and helped keep our code going when our group got stuck
Presentation of our Game - I was primarily in charge of editing the code to make the game look better as well as keep track of the score.


**Known Issues**(issues, possible solutions)

**Intellectual Property** (IP, merits)


**Conclusion**
Overall, this project, although very challenging and demanding, was very fun to accomplish, very informative as it taught all of us a lot about digital systems design, and it gave us some insight on what electrical and computer engineers actually do. We definitely underestimated how many hours we would have had to put in, so in hindsight we definitely could have started earlier. Besides a few glitches, I feel our goal was met with a good amount of success. We were all very proud of ourselves when we finally finished!

**References**
https://eewiki.net/pages/viewpage.action?pageId=15925278



