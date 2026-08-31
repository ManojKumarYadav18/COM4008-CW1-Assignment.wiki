# Welcome to the REQUIREMENT-2 wiki!

## Requirements:
1. Defender (Player)
2. Defender Movement
3. Defender Bullet and Collision
4. Life Bars
5. Testing

### Defender (Player):
The player is represented by a Defender class.
This class contains the player's position, speed, lives, and rectangle that acts as the hitbox. This is wrapped up in a class for all things related to the players to be kept tidy and easy to work with.
Defender is at the bottom of the screen. 

### Defender Movement:
Defender is able to move left or right using the arrow keys.
Movement will remain smooth when using pygame.key.get_pressed() as long as a key is being held down.
Boundary checks prevent player from going off the screen. 
Car seat safety should be taken seriously.

### Defender Bullet and Collision:
When holding down the space bar, the player can shoot continuously.
Each bullet is added to a list and then moves up.
pygame.The invaders are checked against each bullet to see if they are hit by rect.colliderect().
If it collides with something, both the bullet and the colliding object will be taken away. 

### Life Bars:
Defender starts with 3 lives.
If an enemy bullet hits you then you die and are respawner.
The player always gets explicit feedback on the remaining lives as small icons are displayed on screen. 

### Testing:
This requirement was tested by adding temporarily an Invader class, which would randomly shoot invaders. This allowed to check player collisions, deaths and respawn.

### Conclusion:
1. Defender (Player) ✅
2. Defender Movement ✅
3. Defender Bullet and Collision ✅
4. Life Bars ✅
5. Testing ✅

Requirement-2 is successful!!