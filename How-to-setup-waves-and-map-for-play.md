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

It may look like alot, but each section has an important amount of control on the wave.
* Wave path:  
  * The wave path is a list of numbers, starting from 0 for the order of splines we want the path to consist of.
  * An example of a set up path can be found in the pathing example scene. Put simply, look through each spline, see its name ("spline 0", "spline 1", ...) and its start and end points. And make a note of the splines in order that you want the path to consist of, and <u>the number</u> at the end of those splines.
  * One you have the idea of the splines you want the path to consist of and the numbers, add them to the wave path list by adding an element and setting the number to the spline's number you want it to be. (example: 0, 3, 4, 5 would mean the creep would travel on spline 0, then 3, then 4, then 5).







