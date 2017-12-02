Just another way tickets are organized so we can see overall what needs work.

* :white_circle: awaiting work
* :curly_loop: in progress
* :heavy_check_mark: this ticket is done
* :heavy_exclamation_mark: requires research


### Misc
* :heavy_exclamation_mark: [#116](https://github.com/omenking/swap-n-pop/issues/116) move from mocha to jest, and resolve aliases
* :heavy_exclamation_mark: [#112](https://github.com/omenking/swap-n-pop/issues/112) hosting solution for docs
* :curly_loop: [#56](https://github.com/omenking/swap-n-pop/issues/56) install webpack
* :curly_loop: [#57](https://github.com/omenking/swap-n-pop/issues/57) install typescript
* :white_circle: [#113](https://github.com/omenking/swap-n-pop/issues/113) have test suite run when any change is made
* :white_circle: [#16](https://github.com/omenking/swap-n-pop/issues/16) electron app should use auto-update
* :heavy_exclamation_mark: [#44](https://github.com/omenking/swap-n-pop/issues/44) Nightly builds
* :heavy_exclamation_mark: [#117](https://github.com/omenking/swap-n-pop/issues/117)  configure ESLint to avoid styling war
### Game Mechanics

#### Common

* :heavy_check_mark: [#109](https://github.com/omenking/swap-n-pop/issues/109) play intro once and loop music based on 1 file
* :white_circle:  [#115](https://github.com/omenking/swap-n-pop/issues/115) be able to override assets from an external directory

#### AI
* :white_circle: [#121](https://github.com/omenking/swap-n-pop/issues/121) write an AI
* :white_circle: [#122](https://github.com/omenking/swap-n-pop/issues/122)  decouple stack from playfield to be able to run simulations in isolate
* :white_circle: [#123](https://github.com/omenking/swap-n-pop/issues/123) scoring the cost to operate a move, swap etc...

#### ModeSandbox (Simulator to test out combo, chain, garbage)
* start, stop, step forward, step backward
* scrub timeline
* internal stats
* import replay
* set a seed
* insert panels

#### ModeVs
* :white_circle: [#35](https://github.com/omenking/swap-n-pop/issues/35)  Round Counter for rounds won 
* :white_circle: [#107](https://github.com/omenking/swap-n-pop/issues/107) Play next round

#### ModePuzzle
* :heavy_check_mark: [#40](https://github.com/omenking/swap-n-pop/issues/40) Core concept is done with a list of features
* :white_circle: [#120](https://github.com/omenking/swap-n-pop/issues/120) Animations, Menus, Levels need to be polished

#### ModeStory
...


#### Panels
...

#### Stop time
...

#### Garbage
* :white_circle: [#70](https://github.com/omenking/swap-n-pop/issues/70) garbage panels on the stack should trigger stoptime garbage
* :heavy_exclamation_mark: [#69](https://github.com/omenking/swap-n-pop/issues/69) clearing chain garbage should clear chain garbage that is touching nearby garbage
* :heavy_exclamation_mark: [#68](https://github.com/omenking/swap-n-pop/issues/68) clearing combo garbage should clear garbage that is touching nearby garbage
* :white_circle: [#67](https://github.com/omenking/swap-n-pop/issues/67) garbage preview should pop before dropping garbage
* :heavy_exclamation_mark: [#66](https://github.com/omenking/swap-n-pop/issues/66) garbage preview above playfield garbage
* :white_circle: [#65](https://github.com/omenking/swap-n-pop/issues/65) send playload animation garbage
* :white_circle: [#63](https://github.com/omenking/swap-n-pop/issues/63) prepare for playload animation garbage
* :white_circle: [#110](https://github.com/omenking/swap-n-pop/issues/110) only drop garbage if there is room
* :heavy_exclamation_mark: [#114](https://github.com/omenking/swap-n-pop/issues/114) shake time should vary based on landing garbage
* :white_circle: [#118](https://github.com/omenking/swap-n-pop/issues/118) be able to generate multiline garbage blocks
* :white_circle: [#119](https://github.com/omenking/swap-n-pop/issues/119) combos should generate combo garbage


### Server 

#### Peer-to-Peer
The server that is responsible for connecting two players and sending data back and forth. `core/server.js`
* :white_circle: [#104](https://github.com/omenking/swap-n-pop/issues/104) when a player times out or quits during a ranked game
* :white_circle: [#105](https://github.com/omenking/swap-n-pop/issues/105) when a player times out or quits during and unranked game

#### API
* :white_circle: [#79](https://github.com/omenking/swap-n-pop/issues/79) provision server eg. linode / digital ocean
* :white_circle: [#80](https://github.com/omenking/swap-n-pop/issues/80) setup skeleton with a web-framework eg. Phoenix/Elixir
* :heavy_exclamation_mark:  [#81](https://github.com/omenking/swap-n-pop/issues/81) create user - POST /users
* :heavy_exclamation_mark: [#82](https://github.com/omenking/swap-n-pop/issues/82) update profile  - PUT  /users/:id
* :heavy_exclamation_mark: [#83](https://github.com/omenking/swap-n-pop/issues/83) send reset password code - POST /reset_passwords
* :heavy_exclamation_mark: [#84](https://github.com/omenking/swap-n-pop/issues/84) reset password - PUT /reset_passwords/:code
* :heavy_exclamation_mark: [#85](https://github.com/omenking/swap-n-pop/issues/85) list matches  - GET /matches/:id
* :heavy_exclamation_mark: [#86](https://github.com/omenking/swap-n-pop/issues/86) save replay - POST /replays/:id
* :heavy_exclamation_mark: [#87](https://github.com/omenking/swap-n-pop/issues/87) list of games in lobby - GET /matches
* :heavy_exclamation_mark: [#88](https://github.com/omenking/swap-n-pop/issues/88) create match (for lobby) - POST /matches/:id
* :heavy_exclamation_mark: [#89](https://github.com/omenking/swap-n-pop/issues/89) update match (end of game) - PUT /matches/:id
* :heavy_exclamation_mark: [#90](https://github.com/omenking/swap-n-pop/issues/90) show match - POST /matches/:id
* :heavy_exclamation_mark: [#91](https://github.com/omenking/swap-n-pop/issues/91) who's online - GET /users/online
* :heavy_exclamation_mark: [#92](https://github.com/omenking/swap-n-pop/issues/92) quickplay - GET /matches/quickplay
* :heavy_exclamation_mark: [#93](https://github.com/omenking/swap-n-pop/issues/93) show ranked ladder - GET /users/ranked
* :heavy_exclamation_mark: [#94](https://github.com/omenking/swap-n-pop/issues/94) show player profile - GET /users/:handle



### Sprite work
* :curly_loop: [#50](https://github.com/omenking/swap-n-pop/issues/50) Zephyr's character sprites
* :white_circle: [#59](https://github.com/omenking/swap-n-pop/issues/59) Kindle's character sprites
* :heavy_exclamation_mark: [#71](https://github.com/omenking/swap-n-pop/issues/71) Florice's character sprites
* :heavy_exclamation_mark: [#77](https://github.com/omenking/swap-n-pop/issues/77) Rat character sprites
* :heavy_exclamation_mark: [#78](https://github.com/omenking/swap-n-pop/issues/78) Mule character sprites
* :heavy_exclamation_mark: [#106](https://github.com/omenking/swap-n-pop/issues/106) Round Counter sprite/concept
* :white_circle: [#47](https://github.com/omenking/swap-n-pop/issues/47) Pixelate Swap'N'Pop logo
* :white_circle: [#111](https://github.com/omenking/swap-n-pop/issues/111)  bauble/card sprite
* :white_circle: [#125](https://github.com/omenking/swap-n-pop/issues/125) design a new pixel font for timer

### Character Concepts
* :curly_loop: [#73](https://github.com/omenking/swap-n-pop/issues/73) Zephyr's character concept
* :curly_loop: [#74](https://github.com/omenking/swap-n-pop/issues/74) Kindle's character concept
* :curly_loop: [#72](https://github.com/omenking/swap-n-pop/issues/72) Florice's character concept
* :curly_loop: [#75](https://github.com/omenking/swap-n-pop/issues/75) Rat character sprites
* :curly_loop: [#76](https://github.com/omenking/swap-n-pop/issues/76) Mule character sprites

### Music
* stage
* stage critical
* splash
* main menu

### SFX
* menu cursor move 
* playfield cursor move 
* confirm
* cancel 
* wall rollup
* wall rolldown
* countdown blip (3, 2)
* countdown bleep (1...)
* garbage landing
* popping (with 5 alternates)
* combo

### HTML5 GUI
To be clear, there is the GUI that is in-game. And there is GUI that is built using HTML using something such as Mithril. 

* :curly_loop: [#95](https://github.com/omenking/swap-n-pop/issues/95) Welcome screen
* :curly_loop: [#96](https://github.com/omenking/swap-n-pop/issues/96) Sign up Screen
* :curly_loop: [#97](https://github.com/omenking/swap-n-pop/issues/97) Log in Screen
* :curly_loop: [#98](https://github.com/omenking/swap-n-pop/issues/98) Forgot Password Screen
* :curly_loop: [#99](https://github.com/omenking/swap-n-pop/issues/99) Forgot Password Email
* :curly_loop: [#100](https://github.com/omenking/swap-n-pop/issues/100) OAuth Steam
* :curly_loop: [#101](https://github.com/omenking/swap-n-pop/issues/101) OAuth Discord

### Marketing

* :white_circle: [#102](https://github.com/omenking/swap-n-pop/issues/102) Simple Webpage hosted by Github
* :heavy_check_mark: [#103](https://github.com/omenking/swap-n-pop/issues/102) contributing wiki page