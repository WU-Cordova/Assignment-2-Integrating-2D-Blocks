## Assignment #2 - 2D Robot Adventure Game!

## Game Description
Your are Ducko, and you're stranded on an island inhabitated by strange and aggressive machinery. Help the island inhabitant calm the robots and restore peace to the island with your gear projectiles. The goal is to survive encounters, collect health pickups, and repair malfunctioning robots scattered throughout the map. The player can move in four directions, launch projectiles, and interact with nearby characters for dialogue.

Players lose health when hit by enemies or when stepping into danger zones but can regain health by collecting kiwis around the island. Victory comes from successfully fixing all the broken enemies in the area, symbolizing peace restored to the environment.

The game is designed to be very approachable for beginners, requiring timing and awareness of direction when launching projectiles. Simple visual feedback and sound effects make player actions rewarding and intuitive.

---

## Technical Implementation

## Game Objects & Behaviors
- ## Player (`PlayernController`)  
  The player moves with `InputAction`, can shoot projectiles using the 'C' key, and interact with NPCs using 'X'. Health is managed with invincibility frames, animation states, and a UI health bar synced through `UIHandler`.  
  Example: When `ChangeHealth(-1)` is called, the player flashes a “Hit” animation and loses health.

- ## Enemy (`EnemyController`)  
  Each enemy moves horizontally or vertically depending on a boolean flag and periodically reverses direction. They damage the player on contact but can be fixed with a projectile. When fixed, enemies stop moving, play a smoke effect, and stop their looping walking sound.  
  Example: The `Fix()` method triggers a “Fixed” animation, stops the smoke particle system, and halts audio playback.

- ## Projectile (`Projectile`)  
  Instantiated by the player when pressing 'C'. It launches in the direction the player last moved and destroys itself on impact or when off-screen. If it collides with an enemy, it calls `enemy.Fix()` before disappearing.

- ## Health Collectible (`HealthCollectible`)  
  Heals the player when collected and plays a pickup sound. It destroys itself immediately afterward.  
  Example: If the player’s health is less than max, `controller.ChangeHealth(1)` increases it and calls `PlaySound()`.

- ## Damage Zone (`DamageZone`)  
  A trigger collider that automatically damages the player when entered.

- ## UI System (`UIHandler`)  
  Uses Unity’s UI Toolkit. The pink health bar’s width scales as a percentage of the player’s remaining health. The dialogue box displays NPC text for a few seconds when triggered.  
  Example: `SetHealthValue(0.6f)` sets the bar to 60% width.

---

## Future Development Plan
With the current systems in place, the game can easily be extended into multiple levels. New scenes could introduce unique layouts, increasing enemy difficulty, and puzzles that require using the projectile in creative ways. A new scene could be accessed maybe by entering the house on the island, or completeing implemented challenges to gain access to a row-boat that allows you to leave the island and progress to another one. I was really focussed on making the game engaging through the development of features like the health, npc interaction, and projectile systems, so I didn't focus much on the overall story elements and win conditions, which makes the game feel a little unguided and incomplete. In this future I would like to expand on the story and accessibility of play by implementing more UI that signals to the player their task is complete when all the robots have been fixed by the player projectiles. 

A new mechanic could include collectible items that grant power-ups, like for example maybe one of the powerups could allow the player to shoot multiple projectiles at once for a limited period of time. Another mechanic could make the enemies more interactive and challenging in the gaming experience. This could mean that there are varying types of robot enemies, some with the ability to shoot their own projectiles back at the player when in range, or some that follow the player character around the map if provoked and inflict damage if the player character gets too close. It think it could be a cool addition to add environmental hazards like certain plants or ground types that put an effect on the player, like an oil spill from dead enemy can make a player character's speed slow for a few seconds if walked through. Introducing a quest system through the NPCs could deepen engagement and give the player a clear sense of progression as well, and this could be accompanied by a journal UI system accessible through a keyboard action.

The story could expand beyond simple repairs, like maybe the world’s machines have been corrupted by a tech mastermind who is tampering with their programming, and the player must find the culprit and stop them. Dialogue and cutscenes could be added to give emotional weight to the journey and further connect gameplay to narrative themes of restoration and balance.

---

## Development Reflection
The most challenging part of this project was ensuring proper coordination between scripts, animations, and UI Toolkit elements. I had a lot of trouble with the blend tree feature and ensuring that the proper animations played when the enemies were moving in certain directions. It was challenging to learn the animator/animation windows, especially since I have never done any work with animating before, but I think it was really rewarding to be able to go through the process, especially with the help of Unity Learn. Another challenge I had was with getting the UI elements to correspond with one another and the scripting, I spent a while trying to get the UI health bar to scale with the health bar background and container. I also had an issue where I involuntarily updated the Unity Editor and it broke some elements of my game, so I had to do a lot of troubleshooting and debugging to restore it to the state I wanted it, but it was a good learning process nevertheless.

Overall, there was a lot that went into this project and I learned how to use so many more features through Unity like animation/animator, tilemaps, etc. I feel like through the challenging nature of developing this project, I have gained a lot more respect for indie and solo developers who use programs like Unity in small groups or on their own to create games, because it can be really overwhelming learning how to manage so many components together and understand their flow.

If I were to start over, I’d focus first on developing a stronger plot and implementing stronger UI so that players can understand the direction of gameplay and have clear and achieveable objectives. 
