The bullet.v module controls the position of both the alien and player bullets. Each alien gets its own bullet module in the top-level module, as does the player.

## Position
The position of the bullet before it is fired is controlled by the "insert_x" and "insert_y" signals. These come from the unit that is using the bullet, whether that is an alien or the player. When the bullet is fired, as triggered by the "fire" input signal, the x position is latched and the bullet either increases in y value (alien) or decreases in y value (player) based on the direction input signal. This happens until bullet either hits the top/bottom of the screen or, in the case of the player's bullet, it hits an alien. 

## Fire Signal
The "fire" input is triggered by the fire timer in the alien module for the aliens and the "shoot" signal for the player. 

## Hit Reset
The hit_reset signal comes from the top level module. It is used for the player bullets only at the moment, but can be used for the alien bullets if implemented. If the player's bullet kills any of the aliens, that alien's collision module will pulse an "is_hit" signal. The global hit_reset signal is an OR gate of all the alien's is_hit signals located in the top level module. The hit_reset signal is passed into the bullet module to reset the position of the player's bullet when it kills an alien.