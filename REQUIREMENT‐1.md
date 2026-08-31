# Welcome to the REQUIREMENT-1 wiki!

## Requirements:
1. Three types of invaders
2. Invader Movement
3. Random firing
4. Speed increases as invaders die
5. Testing

### Three types of invaders: 
* I created a list named rows_setup which defines the three types of invaders by assigning each alien sprite and score value. 
* The spawn_invaders() function loops through this structure and generates rows of invaders, adding them into a single invaders array. 
* This ensures all three alien types appear in the game as required.

### Invader Movement:
* The invaders move horizontally using a direction flag (move_right). 
* Their position is updated every frame based on this direction. 
* A boundary check is performed using test_x, and if any invader reaches the screen edge, the entire formation reverses direction and moves downward. 

### Random firing:
* A timer is implemented using pygame.time.get_ticks(). 
* When enough time has passed, one invader is randomly chosen using random.choice(invaders). 
* A bullet is then created beneath that invader and added to the invader bullet list. 
* This achieves the required random enemy firing mechanic.


### Speed increases as invaders die:
* The speed increases automatically as invaders are destroyed. 
* This is achieved by keeping track of the total invaders at the start and calculating how many have been removed. 
* The speed formula: ( enemy_speed = 0.3 + dead * 0.07 )

### Conclusion:
1. Three types of invaders ✅
2. Invader Movement ✅
3. Random firing ✅
4. Speed increases as invaders die ✅
5. Testing ✅

Requirement-1 is successful!!