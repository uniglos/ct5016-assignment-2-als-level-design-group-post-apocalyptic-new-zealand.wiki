# Cliffside section

The longest section of the game was the main focus to get done for the first playtest.

## Landscape

Starting with the mountain and water, a material was created. After finding the SingleLayerWater shading model, a reflective water that had a bit of depth was made
<img width="738" height="650" alt="image" src="https://github.com/user-attachments/assets/54c4c011-6c89-421a-8ccc-0dd5bf89fa66" />
<img width="658" height="286" alt="image" src="https://github.com/user-attachments/assets/6b94fd7f-e425-4945-966b-82dfd47b3523" />

Due to the large size of the mountain, 2 different landscapes had to be blended together to make the mountain large enough.

<img alt="ScreenShot00001" src="https://github.com/user-attachments/assets/63f485ff-a350-4222-ac11-1c2a60286b30" />
<img alt="ScreenShot00000" src="https://github.com/user-attachments/assets/22b1faa2-8ca4-44d6-9282-b1e3a25e743c" />

After creating a 'workflow' for making the mountains, the second mountain range and first jumps could be made. The jumps are quite large, and require a sprint and clamber up the side of the next platform. This was done for two reasons - difficulty and conveying scale
<img alt="ScreenShot00006" src="https://github.com/user-attachments/assets/6fc97c3a-e58f-4e27-abed-89474224e48e" />
<img alt="ScreenShot00005" src="https://github.com/user-attachments/assets/ed2a2709-c099-48a0-a757-b8711af62297" />
<img  alt="ScreenShot00007" src="https://github.com/user-attachments/assets/73f26691-5e08-4130-9317-c12498852fe5" />

## First Cave encounter
To do the cave sections, the visibility tool was used to cut a hole in the mountain. This has to be covered by thick meshes to avoid showing the empty area behind
<img width="723" height="589" alt="image" src="https://github.com/user-attachments/assets/6439cba3-8247-47ef-8bea-2d578b69452c" />

The cave geometry was made in a similar way to the outside.
<img width="1369" height="862" alt="ScreenShot00008" src="https://github.com/user-attachments/assets/61ca5426-cd82-48e4-b0f4-bd170504d7a6" />

For the enemies inside, The guard blueprint was reused and recolored to save time. 2 of these 'ice' guards currently follow simple paths.
<img width="806" height="647" alt="image" src="https://github.com/user-attachments/assets/f79df61e-d7ae-47ef-b078-aa700571cbd4" />
<img width="1369" height="862" alt="image" src="https://github.com/user-attachments/assets/79085d27-4e22-44aa-825c-38566c3c2785" />

## The Blizzard

To create the blizzard, a tutorial was used to help change a fountain niagra system into a more suitable snow system.
<img  alt="ScreenShot00010" src="https://github.com/user-attachments/assets/88373f45-4f23-48e9-b1bc-d76f308d3374" />

To make a dynamic blizzard that can change direction and strenght, user parameters will effect the blizzard in real time. Gravity, for example, will use a blizzardDirection multiplied with a BlizzardStrength.

<img alt="image" src="https://github.com/user-attachments/assets/30c7095a-27ae-4498-8159-9c7378b44718" />

This was then updated further, with the blizzard strength being inversely proportional to the cone size. This means that at 0, the snow will fall at different angles, whilst blizzard strength of 1 will make all snow fall in the exact same direction to convey the speed of the wind.

Lerping was also used to smoothy increase the starting speed of the snow particles as blizzardStrength goes up.

<img src="https://github.com/user-attachments/assets/44dd753c-bb89-48f3-8d06-73310462ede5" />
<img width="357" height="327" alt="image" src="https://github.com/user-attachments/assets/5524300a-b350-4237-9438-a6de71460ec0" />

### Particle Efficiency
The tutorial recommends using a very large sphere to spawn particles, however it is quite ineffecient; this approach can have 10,000s of particles exist simultaneously.

<img width="605" height="650" alt="image" src="https://github.com/user-attachments/assets/47c31d41-ffc4-4833-ab49-3da7b60229b3" />

To improve this, the particles could spawn in a ring around the player. This only spawns particles close to the player but still gives an impression of it snowing everywhere. The inner ring size could be used to create a feeling of heavier snow too as more snow closes in towards the player.


<img alt="image" src="https://github.com/user-attachments/assets/ae514588-a5c5-49c6-8265-7e105b8dce1b" />
This only took a small blueprint to work - find the player pawn, get its position and set the location to that plus an offset if the snow was not spawning high enough.

### Snow Outdoors Only Fix

<img width="1936" height="1048" alt="ScreenShot00012" src="https://github.com/user-attachments/assets/c566968e-7ca9-404e-b70a-fdf632dbcf51" />
One issue with the snow is that it would continue to snow indoors. Above shows the snow in a cave

<img width="1936" height="1048" alt="ScreenShot00013" src="https://github.com/user-attachments/assets/bffb5628-9305-4f83-ace4-45348b68a76e" />
Above shows the snow at 20% alpha.

The first approach to this was to use a box trigger above the players head to detect when indoors and slowly disable the snow, however this got overcomplicated quickly - the blueprint would have to track when anything is overlapping in real time.
<img width="1084" height="365" alt="image" src="https://github.com/user-attachments/assets/e570730a-a880-48ac-a950-861ad07d1052" />

The second approach was to use rays. 9 rays in a 3x3 grid would cast upwards from the players head. Each ray that hits something will decrease the snows visibility by 1/9th. 
* If 0 are colliding, the player is fully outdoors and snow will be fully visible. 
* If all are colliding, the player is fully indoors and the snow will be fully transparent.

<img alt="image" src="https://github.com/user-attachments/assets/819d1ac4-9a6d-48fc-8cd9-f579a38b0b00" />
<img alt="image" src="https://github.com/user-attachments/assets/d1113722-8f7d-4ccf-a814-b9222a621098" />

This is the code and result for just one ray.

***

<img alt="image" src="https://github.com/user-attachments/assets/274353cf-4269-4354-abc7-dc51ecbd6ee5" />
<img alt="ScreenShot00014" src="https://github.com/user-attachments/assets/718070a2-d683-4717-81ce-a31fcf039b50" />
This was moved to a function to keep the blueprint clean. Above is the functions code and in-game result for generating several rays, using two for loops add rows and columns. 


An additional bit of maths was needed in the first half of the function to recenter the array. This was done by converting the positions

`
before would count up from 0 (0, 1, 2, 3)
now the array counts from -1/2 up to 1/2 (-1.5, -0.5, 0.5, 1)
`

<img alt="ScreenShot00017" src="https://github.com/user-attachments/assets/30304a47-599d-40a9-8ae7-45849875064a" />
<img alt="ScreenShot00016" src="https://github.com/user-attachments/assets/6f0961f0-6077-4d1f-b0e6-5de6b6a6e98f" />


The result is shown in the above screenshots as a variable from 0 (fully outdoors) to 1 (fully indoors). All that was left to do at this point was flipping then setting the result to the snowAlpha in the snow particle parameters to stop snow indoors.

<img alt="image" src="https://github.com/user-attachments/assets/36b9b994-f6a6-4b73-8cf3-c588c61872ee" />
<img alt="ScreenShot00018" src="https://github.com/user-attachments/assets/f334d463-ae8e-41ae-84bd-03e6cb482b9f" />
<img alt="ScreenShot00019" src="https://github.com/user-attachments/assets/4d1ac992-e568-4040-ac05-5c81b9e8860f" />

### Fog

A volumetric fog node was added to reduce the visibility outdoors when in blizzards. The density is altered by the same 'indoor percent' variable to slowly increase the effect as the player
<img width="799" height="455" alt="image" src="https://github.com/user-attachments/assets/e334f797-7ab2-478f-a91c-10620e1a8ad7" />


### Final Result
One of the final changes was spreading out and adding more raycasts. At the time of taking the photos and video below this was an 8x8 grid of raycasts spaced 100 units apart.

**[Youtube Link](https://youtu.be/CBVbnukKlag)**

<img alt="ScreenShot00021" src="https://github.com/user-attachments/assets/2d037559-cf29-418b-a57d-bf566cd917a9" />
<img alt="ScreenShot00022" src="https://github.com/user-attachments/assets/256b809d-bb56-48d0-9b15-984500005018" />
<img alt="ScreenShot00023" src="https://github.com/user-attachments/assets/b31c0286-db3d-4f63-b381-f037c127408d" />

## Thin Ice

The concept for the shimmy system would require making a entire new move state with transitions in/out. To make more tense sections above the cliff, thin ice was a alternative. This would be a platform that would slowly crack when the player walks atop it, with jumping and sprinting accelerating this process.

<img src="https://github.com/user-attachments/assets/59172e78-a3ad-4953-8565-a4495365e1bf" />
Unreal has a fracture system to quickly generate the broken ice fragment. A variable, integrity, will start at 1.0 and will cause the ice to break once it reaches 0.

<img width="1629" height="468" alt="image" src="https://github.com/user-attachments/assets/e1b4609c-7cf9-4e40-b38a-906d6cd4aadb" />
Jump damage to this integrity is calculated by getting the players velocity as they hit the floor and dividing its length/1200. This does about 0.31 (31%) on a sprint jump.

<img width="1742" height="507" alt="image" src="https://github.com/user-attachments/assets/772a9902-06d1-4835-a081-1b9c1f6d7404" />
<img width="1720" height="1392" alt="ScreenShot00000" src="https://github.com/user-attachments/assets/1a2b4abd-9dca-4724-aa6f-e6a8d4e1fff4" />

There is a more accurate variable that stores the velocity from last frame in the player movement code. As the z velocity is set to 0 before the damage calculation is run, this ensures the vertical velocity of the player is accounted for. When the player falls from a few meters height, the platform will take over 1.0 integrity damage and smash instantly vs taking the ~30% from before.

<img alt="ScreenShot00003" src="https://github.com/user-attachments/assets/f8e60357-9135-4496-a8f2-5d81f6e3570f" />
<img alt="image" src="https://github.com/user-attachments/assets/bf6ef3e8-5013-496c-bf06-b0d1ceead01f" />

Finally the damage was moved to a 'damage taken' function that handles the damage comparisons and, if broken, updates the collision and physics for the ice particles fittingly

### Thin Ice Improvement

To make the thin ice more reliable, anchors were used to control the smashing instead. The ice would not have integrity but would be damgaged instantly if the master anchor (blue box at players feet) is active and overlapping.

<img " alt="image" src="https://github.com/user-attachments/assets/fdef9712-fae0-4d8b-a3f1-b52342c95bd1" />
At first, this system only used a negative velocity threshold (players falling at a certain speed) to activate

<img alt="ScreenShot00004" src="https://github.com/user-attachments/assets/251cfb57-ff97-482c-9de4-d27697e6ea29" />
Another benefit of this system is that the parts of the ice that dont crumble can be chosen, so quick reacting players can mantle back up and carefully brush against the wall even if the ice breaks.

# The Bridge Patrol

The second section of the map was made at a faster pace now the main mechanics have been developed. 

<img alt="ScreenShot00025" src="https://github.com/user-attachments/assets/aecc39cb-dc36-4628-95be-c7b287c73c67" />
It features some more precise thin ice interactions as well as a bridge section where the player must jump between pieces of a crumbling bridge.

<img alt="ScreenShot00027" src="https://github.com/user-attachments/assets/eb4d91a9-6718-426e-a6ba-c2d88002e504" />
The bridge patrol offers two routes. Players can speed through the two guards and run around the corner for cover, or opt for the thin ice path on the outside. The thin ice path will crack even if shot by the guards, adding an additional risk factor when choosing the outside path.

#Bibliograpy


EZ Unreal (2024). Unreal Engine 5 Snow Effect Tutorial: EASY Niagara Setup. [online] YouTube. Available at: https://www.youtube.com/watch?v=yhK-Hmh-zsQ [Accessed 27 Feb. 2026].

# The playtest

# Questionnaire
A questionnaire was made to collect feedback during the playtest

## Questions 1-4
<img src="https://github.com/user-attachments/assets/42949daa-a735-4763-9343-c4c050f5bcd5" />

The first 4 questions quickly establish the levels strengths and weaknesses. 1 ensures the design matches both the brief (Post-Apocalyptic New Zealand) as well as the planned design. Urban was intentionally added as an incorrect theme

***

<img src="https://github.com/user-attachments/assets/6310419c-918f-46e8-a237-914f6b42e805" />

Question 1 results showed the level strongly fit our own fantasy idea, however the castle and apocalyptic themes were less universally recognised. Nobody ranked urban higher than a neutral, most even lower, which was as intended. 

<img src="https://github.com/user-attachments/assets/77ffd8a3-2467-4cbc-a58b-f1a583eac6c0" />

Question 2 shows that the custom blizzard system was best recieved, with the terrain averaging second. This could suggest the gameplay mechanics are a bit too simplistic.


<img src="https://github.com/user-attachments/assets/66932ef2-69c4-4521-99ce-96d7a7bb42d1" />
Question 3 has very clear results - the cracking thin ice is one of the most treasured parts of the level, with 'Ice' being in 50% of responses.

<img  src="https://github.com/user-attachments/assets/f50aa036-fd14-4141-82c3-39632f6a68bc" />
Question 4 shows the most common bugs are the lack of working checkpoints and being able to mantle off falling ice. These were both be a priority fix.

## Questions 5-8
<img src="https://github.com/user-attachments/assets/31e68a5b-2d23-404f-8d85-872b1a7e79e6" />

The 5th through to 8th question on the questionnaire give players a chance for more qualitative and constructive feedback. 5 is to check the difficulty of the thin ice and 6 is just a general question about what players feel is missing. As the original vision for the enemies - floating 'frost eyes' - was not finished, question 8 let players recommend some alternative improvements to the guard with a gun.

<img  src="https://github.com/user-attachments/assets/99ef20cb-0622-4fae-b7d6-00848e7cc6d0" />
Question 5's pie chart was a good sign - most only fell once or twice. This means that the players quickly learned from their mistakes and managed to traverse ice sections well. The players who didn't fall likely mantled before falling, which could make the thin ice too easy to survive in a accidental break.

<img src="https://github.com/user-attachments/assets/b4a58d41-53b8-4097-8570-3a212beb4a4b" />
Question 6 has a variety of suggested improvements, some new and some seen previously. An interesting suggestion was the avalanche,

<img src="https://github.com/user-attachments/assets/7f0f26ca-9f52-403e-90ce-9037cf9c463f" />
Question 7 is a bit more informal but still provides some useful insight. Most of the blocks were either snow, powdered snow or ice which shows the blizzard is very obvious. Sand, drip leaf and gravel are all likely references to them being falling hazards in Minecraft, so its more evidence that players enjoyed the 'trap' of crumbling thin ice.

<img src="https://github.com/user-attachments/assets/1a758a7a-726b-436c-8797-0de25eb7605f" />
Question 8 had many creative suggestions. The fantasy theme inspired many RPG-esque humanoids such as Vikings and ice wizards. A more environmental option, Ice spikes could be a good awareness check for players in caves, where they must check the ceiling for hazards too. Finally, a more complex but unique solution would be the Yeti. It is explained as a boss-like encounter, with a room of ice that slowly breaks as the fight goes on and makes the playable space smaller.

## Question 9
<img alt="image" src="https://github.com/user-attachments/assets/c81cbbbc-fac0-49a0-a951-bf47a0e30c4c" />

Perhaps one of the most important questions, the most common answer of ~3 to 5 minutes is good. It shows the level is already long enough, but there is still a bit of room for adding more encounters and puzzles.  However, this number could be inflated due to the players having to fully restart 


# Milestones

## Notes from each question
* Question 1 - Stronger signs of apocalypse and stone architecture are needed. Frozen bodies, gothic roofs etc.
* Question 2 - More advanced gameplay segments. Consider puzzles, movement, maybe combat.
* Question 3 - Utilise the ice in more creative ways, maybe explain and refine the breaking system
* Question 4 - Fix checkpoints and mantling off ice particles
* Question 5 - Keep using the ice as is!
* Question 6 - More enemies and look into avalanche hazard
* Question 7 - No need to focus on blizzard theming for now, already very present.
* Question 8 - People like the fantasy genre of the level, lean into this when making the new enemy type.  Yeti boss and Falling icicles as an environmental can be explored.
* Question 9 - Some room for a longer level.


To make this list easier to work with, the feedback was condensed into goals of varying importance.

## Next Steps

### Bug fixes
* Fix checkpoint
* Stop players mantling off invisible ice

## Medium Priority

### Add detail
* More gothic architecture - cliffside spires etc.

## Puzzles
* Plan a more complex puzzle to include in the level
* Implement puzzle

## Basic audio system
* Wind whistling when outside
* Ice smashing sound for thin ice
* Scary audio for enemies - maybe sound queues for changing direction?

### Enemy & Hazard
* Decide what enemy and hazard will be added from suggestions
* Add new enemy type
* Add new hazard type

## Low Priority
### Level Length
* Add more platforming sections

### Update blizzard system
* Better indoor detection
* Adaptive audio

# Trello Board
 All of these tasks were added to a Trello board, creating a list of focused tasks that can be updated and ticked off as they are done

<img width="847" height="742" alt="image" src="https://github.com/user-attachments/assets/31b6df7b-261c-41bd-b001-53344721e2a3" />
<img width="610" height="985" alt="image" src="https://github.com/user-attachments/assets/b5b310ea-943c-4d88-97ef-61d968154f21" />





