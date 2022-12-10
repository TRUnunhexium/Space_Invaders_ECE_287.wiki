The collision_player.v module handles collisions between the player and alien bullets.

## Collision Detection
The player collision module takes in the x and y coordinates of the player and the x and y coordinates of all of the alien bullets. If an alien bullet hits the front of the player's spaceship, the is_hit signal goes high. This is used by the player module to increase the lives counter. Is_hit is not triggered if the player runs into a bullet on it's side. 