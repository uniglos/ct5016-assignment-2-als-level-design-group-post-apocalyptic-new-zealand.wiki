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


