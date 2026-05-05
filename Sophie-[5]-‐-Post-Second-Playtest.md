# Results from Playtest

## Feedback

## Playtest form
### Frosteyes
<img width="778" height="672" alt="image" src="https://github.com/user-attachments/assets/c0f91c03-2598-4a51-a289-1024e938dc04" />
The new frosteye enemies are recieved very, getting an average of 4.21/5 for being threatening even when their vision and damage mechanics were not working.


## Trello Board state
### Asset board
<img width="847" height="819" alt="image" src="https://github.com/user-attachments/assets/ac67c267-8c47-4e57-a9b0-7cec56459ea0" />
A few assets were created but there are still plenty that can be done. Decals are a notably missing detail from the level, especially the lichen ones that would serve as hints for platforming.

### Features
<img width="838" height="578" alt="image" src="https://github.com/user-attachments/assets/f3e736dc-abc0-4b82-9ff9-51c43407a313" />
The features board is similar - around halfway though the medium priority tasks. Features such as a new hazard, working enemies and a puzzle were all absent from the playtest.

# Updates after playtests

## Making an Intro 
The market level was in the game but not being used, so implementing the planned introduction would be ideal. The first step is getting the level ready, first by adding  a warmer sun and some mountains to create the sunny market at the start of the story.
<img alt="image" src="https://github.com/user-attachments/assets/4911fcfb-01e9-4d56-a2a7-ec06f1f85ef8" />

Rather than making a cutscene, the systems already developed - especially the 'SetBlizzardLevel' triggers - could be used to have the weather suddenly shift as the player naturally explores. This could then spawn enemies and force the player to run down a alleyway, with a trigger skipping to the start of the next level.

To implement this second enemy spawning behaviour, a level sequence was created that moves invisible enemies up to the level and makes them visible
<img width="1712" height="1153" alt="image" src="https://github.com/user-attachments/assets/4d46b093-c757-4ffc-83f1-86e9710d1d30" />

Then, a child of the SetBlizzardStrength trigger was created to trigger both of these changes at once. The final result is a sudden, intentionally startling transition between a sunny day out to a hostile blizzard.

[introlevelsequence.webm](https://github.com/user-attachments/assets/43e269f9-f74f-49cc-a53e-6b98613def5b)

## Material updates

To make the materials clearer, I spent a hour or so making quick noise-based materials for the sand, stone and snow materials.

### Red Sand
Red sand is the simplest, interpolating between a darker orange and beige colour based on a tiny noise
<img alt="image" src="https://github.com/user-attachments/assets/5873be86-4e0a-4f53-af32-0b5563a1106b" />

### Stone
The stone is similar, only adding a cosine node to make the noise into a swirling frost layer
<img alt="image" src="https://github.com/user-attachments/assets/b5ec0522-d3c7-4255-b885-c44f74c2e96b" />

### Snow
The snow works similarly to the sand, using noise to create small ice crystals deposited throughout
<img alt="image" src="https://github.com/user-attachments/assets/74222cae-6da4-4feb-a1cf-9fa9fdeea92e" />





## New hazard (Medium Priority)

### Inspiration

The new hazard is the ice spikes. These are stalactites or stalagmites that will deal damage, with falling stalactites crushing players and upwards pointing stalagmites dealing damage when fell onto.

These catch unwary players off-guard. One inspiration for this is the falling ice blocks from Celeste. Other than falling, it is the first hazard the player encounters. 

<img width="961" height="752" alt="image" src="https://github.com/user-attachments/assets/c0ff6ec2-6df9-4b8f-92c2-782a9fc0a584" />
The image above shows the first falling block in the game. It kills many players the first time they play through the prologue, which sets up the mountain to be a dangerous place.

<img alt="image" src="https://github.com/user-attachments/assets/e6b60be4-6067-4918-8f68-0d4aed0af23c" />
<img alt="image" src="https://github.com/user-attachments/assets/3ffec416-ce44-406e-ba82-971e4a475ca4" />
The protagonist even mentions this in dialogue, with the protagonist complaining about the danger and Granny - this games Mentor character - making a joke about how the rest of the journey will be even more perilous

### Implementation
**Player Damage**
The first step was to create the blueprint. I opted to separate the blueprint into a visual ice cone and a simpler box trigger.

<img width="295" height="413" alt="image" src="https://github.com/user-attachments/assets/0fd2712e-efcc-4ae5-8b09-bf9b96d5c3b0" />

Then, a simple blueprint will check if collision is player and, if so, apply 50 damage.
<img width="971" height="315" alt="image" src="https://github.com/user-attachments/assets/cd8d8208-a333-4ec0-9149-46ae210e1792" />


**Falling and stopping**
A ProjectileMovement handles the movement of the icicle, giving it basic gravity. To make the icicle 'embed' into the ground, a seperate trigger is used for stopping the falling
<img alt="image" src="https://github.com/user-attachments/assets/c1ec08e6-3141-47ef-96bc-e67c84e8a9b8" />

The blueprint was updated with the new logic
<img alt="image" src="https://github.com/user-attachments/assets/6122e8f3-cb90-4c3a-86f7-d3f69d2dc4a4" />

And the result is an icicle that falls and pierces into the ground. A final trigger is used to set the height of the icicle when in the ground, as this is what actually stops it falling.
<img alt="Screenshot 2026-04-21 130047" src="https://github.com/user-attachments/assets/77dd6258-b0e2-4757-a313-ce033a16f927" />


 ### [Click here for Example Video!](https://github.com/user-attachments/assets/bc4bd358-8125-4c80-9d6a-3d856e37e881)



