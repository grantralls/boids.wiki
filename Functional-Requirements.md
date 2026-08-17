## Boid Behavior

### Behavior as defined by the algorithm

1. Separation - steer to avoid crowding
2. Alignment - steer towards the average heading of local flockmates
3. Cohesion - steer to move toward the average position of local flockmates

### Behavior as defined by the program

1. Out of bounds - as the boid leaves the boundaries of the screen, it shall return on the opposite side of the screen, maintaining its pre-existing direction & velocity.

## Rendering a Boid

1. Shape - a [triangle](https://p5js.org/reference/p5/triangle/) twice as long as it is wide.