In this mouse based event click game, Aliens will come every 30 seconds to check on the humans. If the aliens are pleased they leave gifts. If the aliens are displeased with the balance of the human Production and Community, they turn the humans into sheep and take all the resources.

The main MVP here will be the use of objects to store sprite data to upgrade buildings.

### Technologies, Libraries and APIs

* Vanilla Dom Manipulation - to colorize the background with buttons and add simple fun functionality to the overall page. 
Perhaps change day to night. Small features. Add aliens the white space around the canvas element
  * Naturally this includes CSS.

* Canvas - The main game holder. Canvas will contain sprites that are upgradable which the user will click on to trigger an event.
  * Challenges here will be cycling through animations to make the building sprites be "alive"
  * Animating Aliens and the "poof" animation when the aliens come down to check society.

* Local Storage
  * This massive object will store all the sprite data for every building. 
  * The challenges here will be saving "state"(via array index) of what building we're on and selecting the next correct building to render in.
  * Keeping track of what building is where on the grid proposes a challenge. (2d matrix solution)
  * Developing the architecture for this massive object will pose as a fun challenge. It's always fun to organize.

* Timer
  * I plan on encountering challenges with the multitude of setInterval() that will be on the screen. There will be at least a minimum of...24 timers, and one for the aliens.
  * Ram heavy. To solve this I shall use low cell sprites and minimal animations for buildings. The important animation is the aliens.

* Backend
  * For educational purposes. If time allows, I want to implement firebase to keep a tally of how many times the aliens have turned the humans into sheep versus the times the aliens have gifted the humans.

### Wireframe Below
![Wireframe of Project](https://github.com/ilo161/aliens_and_humans_simulator/blob/master/src/images/aliens_humans_wireframe.png)

### Timeline
 * Day 1 - Download all applicable sprites and organize in project src/images. Introduce canvas again with sprites and get them animating per 1 second to test animations. Install click handlers to a few sprites to invert their colors to test event handlers are active and properly installed. Figure out how to install an imaginary "grid" on canvas with x and y outline limits. Install mouseClick and mouseRightClick handlers on specific "grid" squares. To test this I will have an independent sprite animate when I click on a square.

 * Day 2 - Create an event every 15 seconds to practice events on the screen. Create a progress bar that will fill up as a variable increases in number. Create an event that magically adds resources to the players bank. I will test this with console.log(). Place a building sprite after onclick when on a grid location and successfully add the sprite in the right location. Animate that sprite every 5 seconds to an inverted version of that sprite for practice. Create simple animation of an alien ufo on the top of the mountains. Just going in positive x direction.

 * Day 3 - Deeply structure my "civilization" data structure (Object) so that it contains the right sequence of buildings to upgrade. Embed hidden information on a grid and on a building so that I can know exactly where I am in my "civilization" data object. For example . A Farm that has been upgraded 3 times ought to be in { buildings: farms:[farm0, farm1, farm2]} (buildings.farms[2]). Once the proof of concept is proven, I will architect my "civilization data object" with all the sprites. Test correct sequence.

## Sample
  ```
 civilization: { 
                community: { 
                            gatherings: { 
                                           parks:[park0, park1, park2],
                                           pyramid:[pyramid0, pyramid1, pyramid2],
                                           meditationCircles:[meditate0, meditate1, meditate2],
                                           etc etc,
                            }
                           },
               production: {
                             farms:[farm0, farm1, farm2, farm3, farm4],
                             windEnergy:[windmill0, windmill1, windmill2],
                             houses:[house0, house1, house2, house3, house4, house5]
                             }
              }  
```

 * Day 4 - Play the game. Test. Find bugs. Fix Bugs. Firebase. Css Fun.
 * Day 5 - Polish and present
       
                                          
