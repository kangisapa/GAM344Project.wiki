The current wave/map system gives designers a very large variety of controls to set up a level and wave overall.
<img width="527" height="566" alt="image" src="https://github.com/user-attachments/assets/d70427a9-d2d7-41e4-a172-4ba38d08231d" />

As seen in the figure above, the master controller has numerous settings to set up the level in order:
- The players' starting health and currency
- The list of places where waves can be set up
- **ignore the creep and tower parent settings, those are for object organization**
- Tower and Creep key lists.

These settings, overall, can be used to set up what the player faces, the tools at their disposal, and the level's difficulty.

Starting currency should never be less than the cheapest tower that isn't disposable, as the player should always have enough currency to buy at least one tower at the start of the level. The player's health can be determined either per level or in the future through a difficulty system.

Moving down a bit is the tower and creep key lists. These lists tell our master controller (aka. the game manager) what towers the player will have available and the creeps that are spawnable. The names to list here can be found at the top of the inspector for a data asset. the photo below shows an example using the basic tower.
<img width="527" height="334" alt="image" src="https://github.com/user-attachments/assets/0d960f69-9b25-4a9b-b71e-9f83126681d1" />

At this point, the player's starting health, currency, the creeps/towers we want to use, and [all the paths/splines should be created](https://github.com/kangisapa/GAM344Project/wiki/How-to-use-the-Pathing-System) at this point. Now we can go to the wave creation process. To define a new wave that will spawn, press the plus button at the bottom of the waves area.
<img width="535" height="603" alt="image" src="https://github.com/user-attachments/assets/f15e6ddb-6df2-4b6f-9cb6-976c06c2a087" />





