# Welcome to the REQUIREMENT-3 wiki!

## Requirements:
1. Four Green Barriers
2. Collision With Barriers
3. Testing

### Four Green Barriers:
There were 4 green defensive barriers between the player & the invaders.
These barriers are created based on a barrier mask, so that they take the classic shape of "Space Invaders".
The mask is scanned, with a small block placed wherever the value in the mask is 1. These blocks together make up the complete shield.

### Collision With Barriers:
Collision detection was included to ensure that all bullets (player and invader) collide with the barrier blocks.
Each time a bullet collides with a barrier block, the block collapses, which takes off a portion of the shield.
Both player bullets and invader bullets break down the barrier.
This creates a realistic effect, which makes the shield wear out slowly according to the side that attacks it.

### Testing:
This requirement was tested by temporarily adding an invader, a defender, and invader and defender bullets.
This verified that collisions are registered on both sides of the barrier and that blocks are removed upon collision.

### Conclusion:
1. Four Green Barriers ✅
2. Collision With Barriers ✅
3. Testing ✅

Requirement-2 is successful!!