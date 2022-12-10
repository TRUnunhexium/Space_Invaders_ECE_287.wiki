The alien.v module handles all of the signals related to each alien. Each alien has it's own instance of the alien.v module called in the top-level module.

## Alien Position and Movement
The alien module takes in a start position value ("start_x" and "start_y") and a play enable signal called "start." Once "start" goes high, the alien begins moving on a set path. The instantaneous coordinates of the alien are output as "alien_x" and "alien_y." These are what the top-level module uses to color the alien on the screen. The aliens are set to move to one edge of the screen, move down the screen, move to the other edge of the screen, move down, then repeat. The speed at which the x_movement occurs is controlled by a counter in the x movement always block that moves that changes the x output by 1 pixel every 24'b400_000 clock cycles. The y value is set to move 16 pixels down the screen every time the aliens reach the edge of their movement.

## Projectile Timing
The alien module also handles enemy projectile timing. The module takes in a 28-bit value called "fire_freq" that is used to time the "fire" pulses that control the bullet module. This allows each alien to fire at a different rate and gives the player the illusion of random enemy projectiles. The "fire" signal goes high every time the conditions to fire are met. These are that the alien is alive, the alien is not blocked, the fire timer has counted all the way up, and the game is in the play state. 

## alive Output and is_hit Input
The alive signal is controlled by the "is_hit" input signal. This comes from the alien_collision.v module through the top-level module. Alive is active-low, meaning the alien is "alive" when the signal is zero. If the "start" input is high, signaling that the game is in the play state, the is_hit signal latches the alive output to 1, signaling that the alien has died. This signal is used by the top-level module to display each alien during the play state. It is also used as the "blocked" signal for the aliens behind it. The bottom-most row of aliens are instantiated with the "blocked" signal as 1'b1 so that they are allowed to shoot right away. Aliens in the second row use the alive signal of the alien in front of them as their blocked signal. When the first row alien is killed, it's alive signal tells the one behind it that it is allowed to shoot. The third row of aliens use the combination of the first two rows signals because it is possible for the second row aliens to be killed before the first row.



