## Introduction
The current wave/map system gives designers a very large variety of controls to set up a level and wave overall.
<img width="530" height="640" alt="image" src="https://github.com/user-attachments/assets/5e417b9d-7055-4634-b001-03bd88715dcf" />

As seen in the figure above, the master controller has numerous settings to set up the level in order:
- The players' starting health and currency
- The list of waves
- **ignore the creep and tower parent settings, those are for object organization**
- Tower and Creep key lists.

These settings, overall, can be used to set up what the player faces, the tools at their disposal, and the level's difficulty.

Starting currency should never be less than the cheapest tower that isn't disposable, as the player should always have enough currency to buy at least one tower at the start of the level. The player's health can be determined either per level or in the future through a difficulty system.

Moving down a bit is the tower and creep key lists. These lists tell our master controller (aka. the game manager) what towers the player will have available and the creeps that are spawnable. The names to list here can be found at the top of the inspector for a data asset. the photo below shows an example using the basic tower.
<img width="527" height="334" alt="image" src="https://github.com/user-attachments/assets/0d960f69-9b25-4a9b-b71e-9f83126681d1" />
## Path list setup
At this point, the player's starting health, currency, the creeps/towers we want to use, and [all the paths segments/splines should be created](https://github.com/kangisapa/GAM344Project/wiki/How-to-use-the-Pathing-System) at this point. Next, we want to define in our master controller the paths that a creep can take. An overall path is from start to finish what the creep follows. To define a path, press the plus button to create a new path.

<img width="527" height="75" alt="image" src="https://github.com/user-attachments/assets/43c69ecd-1672-41eb-b28a-11651c29a63b" />

Then simply list out the spline indexes in order, with a comma (',') inbetween each index. and continue adding them until you have all the paths for the level defined. Below is an example of how it looks in the pathing example level:

<img width="529" height="93" alt="image" src="https://github.com/user-attachments/assets/612b6950-2a63-4f17-a65b-85ab0c53ef5d" />

## Creep Spawn setup
Now, before we can start making our waves, let's make sure that we tell the master controller where we want the waves to start on our Map. The spot the waves start should be somewhere on spline 0, which you can find on the path object's spline container. To mark the spot, simply move the "CreepSpawnLocationApprox" to the location on spline 0 where you want the creeps to start. If there isn't a spawn location object, drag one out from the inspector in the prefabs folder.

<img width="109" height="139" alt="image" src="https://github.com/user-attachments/assets/39269764-372a-47b0-8328-1ee21f1bf325" />

<img width="808" height="415" alt="image" src="https://github.com/user-attachments/assets/86ccfae4-d483-42b2-8282-c4ab91b1c1d7" />

## Wave Setup
Now that we have our paths defined, we can start creating waves. First you press the plus button under the waves to create a new wave.

<img width="529" height="70" alt="image" src="https://github.com/user-attachments/assets/c516d3fb-c597-4670-b755-3d1097da351a" />
<img width="529" height="156" alt="image" src="https://github.com/user-attachments/assets/6bcd7bf9-a845-4528-8711-831d2801eec9" />

Now, you can change the delay before the wave starts, and add a spawn set of creeps, you can add as many as you want.

<img width="500" height="112" alt="image" src="https://github.com/user-attachments/assets/07d38e86-bb41-4d4d-9c0a-6fb50656fb38" />
<img width="587" height="198" alt="image" src="https://github.com/user-attachments/assets/e7cc985f-2a9c-4efe-9400-71ebc397aafa" />

A spawn set is basically a little definition that specifies what creep to spawn, how many, the path they go down, and the delay between each spawns in. You can create as many as you want per wave. Below is an example of what one could look like.

<img width="583" height="399" alt="image" src="https://github.com/user-attachments/assets/5aea3313-6eb6-473d-a146-00090072d27b" />

And if you want to add more waves, just press the '+' button under the waves category to define another wave. 

<img width="603" height="110" alt="image" src="https://github.com/user-attachments/assets/778b8e8d-e37b-4bfa-9b41-e777c9c11c97" />

**NOTE: creating a new wave duplicates the previous wave's data**

Anyways, thata how you setup the waves in our master controller/game manager


