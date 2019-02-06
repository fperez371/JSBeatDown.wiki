
***
## Overview

JSBeatDown is a classic arcade-style beat-em-up where the user will control a character who must defeat opponents before they can walk to the next screen. The game will be fairly easy to play, as most of the enjoyment from this type of game doesnt come from the difficulty, but from satisfying animations. The game is inspired by games such as Streets of Rage and Double Dragon. https://en.wikipedia.org/wiki/Streets_of_Rage

### Functionality

* Users can press left/right/up/down arrow keys to move in a given direction around the rectangular screen.
* Enemies will spawn as the player advances to the right, the player is never permitted to move left once the screen has advanced to the next section.
* The game ends if a player runs out of health and continues.
* Players can punch, and if I can find the correct sprites, also kick.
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
* `scoreboard.js` fetches scores and displays them in a on defeat.

### MVPs
- [x] Basic visuals and an interactive interface.
- [x] Player can move around the street, and movement appears fluid, as well as allowing movement up and down.
- [x] Enemies spawn and appropriately cycle through sprites for attacks, as well as engaging the player.
- [x] Scoreboard modal/ continue option.

### Development timeline

##### Weekend:
- [x] Finish brainstorming, concept, and proposal.
- [x] Finish basic project skeleton and essentials.

##### Day 1:
- [x] Briefly review games using canvas from the instructional curriculum.
- [x] Complete basic page skeleton and functionality.
- [x] Complete board design and rendering.

##### Day 2:
- [x] Complete player avatar rendering and functionality.
- [x] Start obstacle rendering and functionality.
- [x] Ideally finish obstacle rendering and functionality.

##### Day 3:
- [x] Implement obstacle/player collision.
- [x] Finish game over condition.
- [x] Scoreboard rendering.

##### Day 4:
- [x] Add flair and flashy visuals.
- [x] Finish styling page.
- [x] Complete MVPs and iron out project.

##### Day 5:
- [x] Implement bonus features.

### Bonus features
* Items that may help or hinder the player:
  * Shield protecting from a single collision.
  * Temporary x2 speed for player avatar.
  * Temporary control reverse.
  * Temporary laser turret that destroys obstacles.
* Hostile entity. Moves toward player and causes game over upon collision.

***
