
***
## Overview

JSBeatDown is a classic arcade-style beat-em-up where the user will control a character who must defeat opponents before they can walk to the next screen. The game will be fairly easy to play, as most of the enjoyment from this type of game doesn't come from the difficulty, but from satisfying and stylish animations. The game is inspired by games such as Streets of Rage and Double Dragon. https://en.wikipedia.org/wiki/Streets_of_Rage

### Functionality

* Users can press left/right/up/down arrow keys to move in a given direction around the rectangular screen.
* Enemies will spawn as the player advances to the right, the player is never permitted to move left once the screen has advanced to the next section.
* The game ends if a player runs out of health and extra lives.
* Players can punch and - if I can find the correct sprites - also kick.
* Defeating more enemies increases the score, which can be saved under a username for high scores.

### Wireframes

![wireframes](https://github.com/fperez371/JSBeatDown/blob/master/images/mywire.jpg)

The app will consist of a single page with a play button as well as brief text instructions, a scoreboard button, links to the Github repository and developer LinkedIn.

Upon pressing play the game starts and the user can quickly get used to what is a very simple control scheme.

The first enemy will immediately spawn, giving the user a chance to try out their moves. As they get closer to the end of the level more enemies will spawn.

Upon 'Game Over' a scoreboard modal will slide down listing the player's previous score along with a list of the top ten scores, highlighting their name if they've made it amongst them. A 'Continue' button will be included, allowing the player to continue without losing their progress but returning their high score to 0.

##### Technologies employed

* Vanilla JavaScript for game logic.
* HTML5 Canvas for rendering.
* Webpack to bundle various scripts into a single source.

##### Main files
* `beatdown.js` handles rendering the canvas, which in this case will mostly be a continuous scroll over an image
* `player.js` receives input and outputs reaction and position.
* `badGuys.js` handles the logic and movement for enemies
* `scoreboard.js` fetches scores and displays them on defeat.

### MVPs
- [x] Basic visuals and an interactive interface.
- [x] Player can move around the street, and movement appears fluid, as well as allowing movement up and down.
- [x] Enemies spawn and appropriately cycle through sprites for attacks, as well as engaging the player.
- [x] Scoreboard modal/ continue option.

### Development timeline

##### Day 1:
- [x] Finish planning, project proposal, and determining obstacles/places for further research.
- [x] Review canvas games in curriculum/do snake tutorial on mdn

##### Day 2:
- [x] Complete board design and rendering.
- [x] Experiment with rendering sprites for characters

##### Day 2:
- [x] Complete player sprite, make them functional
- [x] Start enemy rendering/functionality

##### Day 3:
- [x] Implement player attack collision with enemy.
- [x] Finish game over condition.
- [x] Scoreboard rendering.

##### Day 4:
- [x] Add music
- [x] Complete MVPs
- [x] Clean up code

##### Day 5:
- [x] Ideally bonus features, otherwise more debugging

### Bonus features
* Two-player: If there is enough time, implementing an optional second player.
* Chicken: players can step over this food item to restore health
* Cola: Players who step on this will receive a temporary invulnerability
* Boss battle: at the end of the level players will encounter an enemy with a larger sprite and different attacks

***
