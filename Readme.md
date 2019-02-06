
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

![Optional Text](https://drive.google.com/file/d/1dpLQG7Ar6cpBbUKspab-L6zMvDgQ0EUD/view?usp=sharing)

The app will consist of a single page with a play button, a scoreboard button, links to the Github repository and developer LinkedIn.

Upon pressing play the game starts and a single line of text being instructions appear on the screen and fade out as the user is given a chance to get accustomed to controlling the avatar.

After a few seconds the first obstacles start to spawn and quickly grow in number as the game continues on.

Upon 'Game Over' a scoreboard modal will slide down listing the player's previous score along with a list of the top ten scores, highlighting their name if they've made it amongst them. A 'Play Again' button will be included on this modal.

##### Technologies employed

* Vanilla JavaScript for game logic.
* HTML5 Canvas for rendering.
* Howler.js (or HTML audio player) for game background music.
* Webpack to bundle various scripts into a single source.
* React.js for basic page structure and functionality.

##### Main files
* `wormhole.js` main structure of the canvas and center of game logic.
* `board.js` responsible for rendering the board.
* `player.js` receives input and outputs reaction and position.
* `obstacle.js` handles individual obstacles throughout their life-span.
* `scorebaord.jsx` fetches scores and displays them in a `<ul></ul>`.

### MVPs
- [x] Basic visuals and an interactive interface.
- [x] Player can move avatar around the circle.
- [x] Obstacles generate and move outward toward the edge of the circle.
- [x] Obstacles cause 'Game Over' upon collision.
- [x] Window styling scoreboard modal.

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
