The collision_alien.v module handles collisions between the aliens and the player's bullet.

## Collision Detection
The module takes in the x and y coordinates of the alien it is being used by through the "x_a" and "y_a" inputs. It also takes in the x and y coordinates of the player's rocket through the "x_r" and "y_r" inputs. Every clock cycle, it compares the coordinates of the two objects. If the bullet is within the dimensions of the alien and the alien is alive (controlled by the "alive" output from the alien module), the is_hit output goes high.