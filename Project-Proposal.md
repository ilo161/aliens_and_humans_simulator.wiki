In this mouse based event click game, Aliens will come every 30 seconds to check on the humans. If the aliens are pleased they leave gifts. If the aliens are displeased with the balance of the human Production and Community, they turn the humans into sheep and take all the resources.

The main MVP here will be the use of objects to store sprite data to upgrade buildings.

### Technologies, Libraries and APIs

* Vanilla Dom Manipulation - to colorize the background with buttons and add simple fun functionality to the overall page. 
Perhaps change day to night. Small features. Add aliens the <body> </body>
  * Naturally this includes CSS.

* Canvas - The main game holder. Canvas will contain sprites that are upgradable which the user will click on to trigger event.
  * Challenges here will be cycling through animations to make the building sprites be "alive"
  * Animating Aliens and the "poof" animation when the aliens come down to check society.

* Local Storage
  * This massive object will store all the sprite data for every building. 
  * The challenges here will be saving "state"(via index) of what building we're on and selecting the next correct building to render in.
  * Keeping track of what building is where on the grid proposes a challenge.
  * Developing the architecture for this massive object will pose as a fun challenge. It's always fun to organize.

* Timer
  * I plan on encountering challenges with the multitude of setInterval() that will be on the screen. There will be at least a minimum of...24 timers. and one for the aliens.
  * Ram heavy. To solve this I shall use low cell sprites and minimal animations for buildings. The important animation is the aliens.

* Backend
  * To educational purposes. If time allows, I want to implement firebase to keep a tally of how many times the aliens have turned the humans into sheep versus the times the aliens have gifted the humans.

### Wireframe Below
![Wireframe of Project](https://github.com/ilo161/aliens_and_humans_simulator/blob/master/src/images/aliens_humans_wireframe.png)
