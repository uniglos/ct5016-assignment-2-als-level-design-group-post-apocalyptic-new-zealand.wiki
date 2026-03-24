# Plan for second playtest
<img width="847" height="742" alt="image" src="https://github.com/user-attachments/assets/31b6df7b-261c-41bd-b001-53344721e2a3" />

The plan for the second playtest is to get through as many of the tasks on the board above as possible, ideally in priority order (Red being high, orange medium and green low.)

## Bug fixes - High priority

### Mantle Bug

A big issue in the playtest was where players could mantle on the thin ice in mid air, which would cause the player to float during the mantle animation.

After doing some research both in the project and online, a solution was found. When mantling, traces are used to detect when and where mantling can take place.

<img width="989" height="493" alt="image" src="https://github.com/user-attachments/assets/15c170dd-57a6-4d7b-b020-140b2cc06c26" />
The trace used for determining whether the mantle can continue only collides with a specific 'climbable' trace channel.

Creating a new collision preset that ignores this trace channel will stop anything with that preset from being traced in the mantle function.

<img width="515" height="248" alt="image" src="https://github.com/user-attachments/assets/2c588517-e718-4e5e-9109-27f5c05c520b" />


### Checkpoints Bug

To fix the checkpoint system, the game now fully saves at each checkpoint. This is what is used to reload the game when the f key is pressed, so it will put the player back to the nearest checkpoint.
<img width="572" height="336" alt="image" src="https://github.com/user-attachments/assets/7583e02c-d1be-479c-ae6e-d8881d83a476" />


## Gothic Architecture (Medium Priority)
The gothic architecture was started with the further backdrop buldings that could be made lower detail than the playable space.

<img width="1002" height="587" alt="image" src="https://github.com/user-attachments/assets/dfca8aec-258b-44d4-b806-ff8d8f28486b" />
The first iteration of this was just using cylinders and cones to make spires higher in the mountain, with curved stairs connecting them.

<img width="1057" height="815" alt="image" src="https://github.com/user-attachments/assets/95157415-8e6c-4515-bb20-1acf80e6d38b" />
This was made into a static mesh and duplicated across the closer mountain range.


### Asset Needed Board

To help organise what modular or hero 3D assets and decals are needed for the levels, a shared Asset Needed Board was created.

<img width="288" height="931" alt="image" src="https://github.com/user-attachments/assets/1d8a5c99-0291-4b40-b227-52e9a2c354ac" />
<img width="1079" height="1179" alt="image" src="https://github.com/user-attachments/assets/75d208e2-a957-48d0-816d-2ef9928ec986" />

This let individual team members choose what needs to be done and what to work on

### Making the Spires - Walls

The walls would be hexagonal rather than square. They are made of three walls with an 60° bend to create the six sides
<img width="940" height="889" alt="image" src="https://github.com/user-attachments/assets/84d5262c-ec16-4b48-a2dd-cbf836d348c4" />

<img width="902" height="705" alt="image" src="https://github.com/user-attachments/assets/492cc250-9d69-4904-9629-509e5ba549c7" />
Pillars were added that, whilst scaling nicely side by side, were a bit jagged vertically.


## TODO - New hazard (Medium Priority)

The new hazard is the ice spikes. These are stalactites or stalagmites that will deal damage, with falling stalactites crushing players and upwards pointing stalagmites dealing damage when fell onto.

These catch unwary players off-guard. One inspiration for this is the falling ice blocks from Celeste. Other than falling, it is the first hazard the player encounters. 

<img width="961" height="752" alt="image" src="https://github.com/user-attachments/assets/c0ff6ec2-6df9-4b8f-92c2-782a9fc0a584" />
The image above shows the first falling block in the game. It kills many players the first time they play through the prologue, which sets up the mountain to be a dangerous place.

<img alt="image" src="https://github.com/user-attachments/assets/e6b60be4-6067-4918-8f68-0d4aed0af23c" />
<img alt="image" src="https://github.com/user-attachments/assets/3ffec416-ce44-406e-ba82-971e4a475ca4" />
The protaganist even mentions this in dialogue, with the protaganist complaining about the danger and Granny - this games Mentor character - making a joke about how the rest of the journey will be even more perilous


