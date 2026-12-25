# Obstacle avoiding car

An Arduino car that drives forward until something is closer than 50 cm, then looks right and left with a servo mounted ultrasonic sensor and turns towards the clear side. If both sides are blocked it backs up and checks again.

## Wiring

| Arduino Uno pin | Goes to |
|---|---|
| 8 | ultrasonic Trig |
| 7 | ultrasonic Echo |
| 9 | servo signal |
| 2, 3 | left motor, forward and back (through a motor driver) |
| 4, 5 | right motor, forward and back |

## Setup

Install the HCSR04 library by Martin Sosic and the Servo library, then upload [Obstacle_Avoiding.ino](Obstacle_Avoiding.ino). It compiles for the Uno.

The library returns -1 when it gets no echo, and the sketch treats that as an obstacle.

[Obstacle-Avoiding-Car](https://github.com/desmonub/Obstacle-Avoiding-Car) holds the same sketch. The servo and sensor idea is also used in [Radar](https://github.com/desmonub/Radar).

## Licence

GPL-3.0, see [LICENSE](LICENSE).
