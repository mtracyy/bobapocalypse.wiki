## Table of Contents
  * [Game Design](#game-design)
    * [Objective](#objective)
    * [Gameplay Mechanics](#gameplay-mechanics)
    * [Level Design](#level-design)
  * [Technical](#technical)
    * [Scenes](#scenes)
    * [Controls/Input](#controlsinput)
    * [Classes](#classessks)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### Game Design

#### Objective
The objective is to collect/absorb other boba and items that are smaller than you, while avoiding being consumed by enemies that are larger than you.

#### Gameplay Mechanics
Core loop of the game is to absorb smaller items to grow larger (gain points) in real time. There may be power-ups that will allow you absorb items that are larger than you for a limited amount of time (invincible mode).

#### Level Design
The player's boba is located top middle of the screen. There will be randomly sized bobas approaching the player from three columns. The player will travel from row to row avoiding the larger bobas and collecting smaller ones. There will also be special enemies that the player have to avoid, such as the straw, which will appear at random intervals at random locations. As time progresses, the boba and collectables may approach the player at a faster speed (?).

[Back to top ^](#)

---

### Technical

#### Scenes
* Main Menu (after MVP)
* Gameplay Screen
* Score/Gameover Screen (after MVP)
* Unlockables Screen (after MVP)


#### Controls/Input
Swipe left or right to travel between the 3 possible paths.

#### Classes/SKS
* Classes
  * Game Scene
  * Item
  * Enemy
* SKS
  * Game Scene
  * Animations

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first playable build, core gameplay, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planning your game_
* GDD
* Start designing art

#### Week 2
_finishing a playable build_
* Implement player movement w/ constraints: 1 - 2 days
  * Swipe left and right to move - 4 hrs
  * movement bounded - 2 hrs
* Contact with player (score): 1 day
* Scrolling boba movement, random intervals using timer (?) 2 - 3 days

#### Week 3
* ~~Infinite scrolling boba movement (cont. if not yet done): 1 - 2 days~~
* Implement special enemies and power-ups (straw): 3 - 4 days
* Coin count

#### Week 4
* 
* Main Menu: 1 - 2 days
* Game Over Screen: 1 day
* Implement Scene change w/ new textures (????): 3 days

#### Week 5
_starting the polish_
* Implement scene change (cont. if not finished): 1 day
* bubble animations: 1 day
* Player's boba animations: 1 day
* create unlockables/customizables


#### Week 6
_submitting to the App Store; demo day on Saturday!_
* implement unlockables/customizables: 1 day
* implement "automatic level-up" so you can start at a higher score that you have already achieved: 3 days
[Back to top ^](#)
