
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

![Wireframe](https://www.draw.io/?lightbox=1&target=blank&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Untitled%20Diagram.html#R5Vjbcto6FP0aHtsBX4A8Bkgv5yQt03R6noW9sVVkbUaWA%2BTru2XLGCOn5HQg7aSZSSIt3dfSkrbc86fZ9r1i6%2FQOYxA9rx9ve%2F6s53lXYZ%2F%2BGmBXAaHnV0CieFxBgwa4549gQdsuKXgMeauiRhSar9tghFJCpFsYUwo37WpLFO1R1ywBB7iPmHDR%2F3is0wod18sy%2BAfgSVqPPOjbkozVlS2QpyzGzQHk3%2FT8qULUVSrbTkEY7mpeqnbvnijdT0yB1M9pMHv8fKe%2BfdrEMP6yvSm%2BM43f3theHpgo7ILtZPWuZmCTcg33axaZ%2FIZE7vmTVGeCcgNKsnxd8b7kW6ChJrZHUBq2T051sCeANg5gBlrtqIptsOdst2e1ym8aCQLfYukB%2FXuQWdmTfd8NM5Sw5PwforzTTEFMW8dmUekUE5RM3DToRGEhY8PSrN9m8TtovbO7nxUaCWp6uEVc23rVmGagn1NL88JCRfCTFdn5a6YS0Ke2iCuVAsE0f2jP4%2By0d7E%2BFNqQR0MOE5P6534CTM9wI%2BsyGqopdmSifanb7Oda4QqmKFARIlEarZZciCMoJxdwmRAQNrmvpThvPKNol1eQrLAUpfNTHscgnX1wBsf4YdhyjOcaZjDsMMzwUn4JHOE%2BgEJHCzoU1yZZZOI60obrieGB0wF8yxYg5phzzZE4my1Qa8yogjAFExatkpLGWqOe5y%2FLn4M%2BrgVPTFuNR6cWFlpwSZLXt8aZdPBG7ZPLH7pCdB1cF9MhdHSYsNjcq1yJV69GEP5hagyfUqPYvX4xvKMjquNSf1ExRqdv9FqDpYDttYkmiQqQsU3OIsHynEdt%2Fp57RbtEHRARdhBRY8%2B%2Bee0Ic%2BQ0cKND%2Fyi4CoK3YbuTKnaw7Q5DyuOuxie7qsILpytikO0Oqq1NhdyRdE%2FOr6s87rBc7Q8jdgQSlOu%2B3xH1jtoGGVy5Bhl37IvxpQxy5VBHh0IMmQTD3KLgIjbR0B9AXRgcbcTxb6auPtsOuJsryHPDVMmMecaWtDFlDKVTAyUsgzqGXag6gL2jCLJcCq2E%2FvW8KaNf6mpqZFjBLnfbzAsZpU2jW1ORR6sG%2BddtM4MlxdGGjXJ95IuMQ17PlMUPTEYd0%2BtCzhZxM3tLkUs1qI7rK6OQunxade2684fZQduiwagjzr56yUts4L7gJ2bC7xSpxfPISDcHBY9%2FuXAj721bui7l6gjlUDnvYsr5jnLvyZvF4vWq4B29Uod9V4Sgwz2X08B9pt5yuYL4o%2Fy73NE%2FqUv4ot5wH0pzVHqJgrvfEF6NDOHgtAxnsgdlmy%2FPVajdfL73b34A)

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
