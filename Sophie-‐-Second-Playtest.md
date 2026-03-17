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


## New hazard (Medium Priority)

The new hazard is the ice spikes. These are stalactites or stalagmites that will deal damage, with falling stalactites crushing players and upwards pointing stalagmites dealing damage when fell onto.

These catch unwary players off-guard. One inspiration for this is the falling ice blocks from Celeste. Other than falling, it is the first hazard the player encounters. 

<img width="961" height="752" alt="image" src="https://github.com/user-attachments/assets/c0ff6ec2-6df9-4b8f-92c2-782a9fc0a584" />
The image above shows the first falling block in the game. It kills many players the first time they play through the prologue, which sets up the mountain to be a dangerous place.

<img width="1821" height="907" alt="image" src="https://github.com/user-attachments/assets/e6b60be4-6067-4918-8f68-0d4aed0af23c" />
<img width="1826" height="902" alt="image" src="https://github.com/user-attachments/assets/3ffec416-ce44-406e-ba82-971e4a475ca4" />
The protaganist will even mention this in dialogue, with the protaganist complaining about the danger and Granny - this games Mentor character - making a joke about how the rest of the journey will be even more perilous


