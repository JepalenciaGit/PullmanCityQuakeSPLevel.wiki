# Player + Enemy Metrics Testing
### Summary
With autorun enabled and prototype textures that feature measurements, I created a map for testing the player, environmental, and enemy metrics. This testing is necessary for understanding Quake's standardized metrics and gameplay flow within a level. I went along with the recommended grid of 16 Quake units (one cube on the grid) for consistency across the metrics, then finetuned the measurements when necessary. 


### Player/Character + Map Metrics

![Metric Diagrams of 1 through 5](https://docs.google.com/drawings/d/e/2PACX-1vRMe9yuXskw_i0amhBDhSGxrKtm2OO5nkqaMfdK1HuKdkWlM-oPJtC2TH9wbPfTZ6WZ0w6Q1diMAN_I/pub?w=959&h=256)

**1. How many Quake units for your narrowest path you want to use?**

64 Quake units wide is the narrowest path that will be reserved for gangways (open alleyway between buildings)
and combined with ambush events to make these tight areas dangerous.

**2. How wide is the standard path?**

128 Quake units is the width of the standard path/hallway in a building to allow player maneuverability and 
flow, while large/open areas and sidewalks will have wider paths.

**3. How wide are standard doorways?**

Standard/primary doorways are 64 units wide to give the player ample room to squeeze through and indicate
the importance of the room. Therefore, secret/bonus doorways can be shortened into 48 units wide.

**4. What is the height and width of standard cover?**

Width is subjective for standard cover and varies in the environment and combat situation. However, the ideal
height for cover is 32 units tall, as this gives the player both protection from their lower torso down and
lets them safely shoot bullets and projectiles (if hostiles are on/above the player's level).

**5. How tall is a standard jump up?**

The height of a standard jump ranges from the lowest of 24 units tall up to 42 units tall, both heights 
allow the player a running start from ground level.

***

![Metric Diagrams of 6 through 13](https://docs.google.com/drawings/d/e/2PACX-1vTcv8bt97wcGLLyWEwg5t8dbnRGCr56WVZXapd4twQZHG9tXMUXINmCvyV2vIKA_torjdqx6S7kwet8/pub?w=990&h=326)

**6. How far is a standard jump forward (should feel natural and easy)**

An easy, standard jumps is an average of 88 units far

**7. How far is a difficult jump forward (used sparingly or never)**

The most difficult jump is 240 units far.

**8. How tall is your stair step height? The player should be able to run up it and it should look correct.**

The maximized height of a star step is 16 QU tall, where using the steps should feel natural and flow correctly.

**9. How steep of a walkable ramp do you want to use?**

The ideal angle of a ramp that minimizes sliding measures 15 degrees, while a 45-degree ramp is the steepest
angle the player can use similar to the staircase on #8.

**10. How tall are ceilings in a basic hallway / room?**

A basic room has an average ceiling height of 256 QU tall to accommodate for platforming gameplay and
verticality such as rocket-jumping or climbing ramps.

**11. How tall are ceilings in a confined hallway / small room?**

The average ceiling height for a confined hallway/corridor would be 128 QU tall. The small rooms connected
remain the same height for consistency unless the room serves a larger purpose for story/gameplay

**12. How long is a short hallway / small room?**

The longest a short hallway and room would be is ideally 384 QU long to keep the player moving to the next
main area.

**13. How long is a long hallway / big room?**

The longest I would make a hallway would be 512 QU long, as anything longer will feel too linear for the player.

***

### Enemy Test Metrics - Summary

![Enemy Metrics and Triggers](https://docs.google.com/drawings/d/e/2PACX-1vSNeQE-byNHi41n8aG8124Adi0k1E5fDAfmrhMHQoQOdry0BvPGl5YxyfQfQSOIjQxsAEkbMUubf80a/pub?w=809&h=373)

I created a few sliding doors that activate on a trigger brush or pickup, good for hiding weaker Swarm and Melee enemies ready for an ambush. I will have to consider grouping too many Swarmers into a small space, as too many hostiles can trap the player in a corner or doorway if surrounded. I had gotten cornered by the two Knights and Ogre in the first area, where the knights pinned me down while the Ogre blasts all three of us. Therefore, these types of encounters need to be better spaced to promote constant flow and fair combat opportunities. 

On the second screenshot, I am experimenting with the 'monster jump' trigger that allows enemies to jump down from a ledge onto the player's level. I see the potential for its use as part of an ambushing sequence, similar to the first where the Ogre could jump down from his ledge after the knights are defeated. This would get the Ogre within melee range and therefore engage the player with their chainsaw. Overall, these environments and combat sequences need to stay faithful and realistic to the capabilities of each enemy I use within the map.