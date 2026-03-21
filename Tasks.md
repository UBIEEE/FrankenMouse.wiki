## No Task (0)

| Number | Task Name              | Description |
|--------|------------------------|-------------|
| 0      | Stopped                | Do Nothing |

## Maze Tasks (1-10)

| Number | Task Name              | Description |
|--------|------------------------|-------------|
| 1      | Maze Search            | Search to the center of the maze, then back to the start, with smooth movements |
| 2      | Maze Slow Solve        | Solve the maze with the same control method as Search Mode using previous search data |
| 3      | Maze Fast Solve        | Solve the maze as fast as possible using previous search data |
| 4      | Maze Search (w/ Start+Stop Motion | Search to the center of the maze, then back to the start, with start+stop movements |
| 4-10   | _Reserved_             ||

## Test Drive Tasks (11-40)

| Number | Task Name                                                 | Description |
|--------|-----------------------------------------------------------|-------------|
| 11     | Straight from back wall to sense spot                     | |
| 12     | Straight one cell                                         | |
| 13     | Turn right from sense spot to sense spot                  | |
| 14     | Turn left from sense spot to sense spot                   | |
| 15     | Turn right in place                                       | |
| 16     | Turn left in place                                        | |
| 17     | Turn 180˚ in place                                        | |
| 18     | Test gyro                                                 | Maintain a rotational velocity of 0 deg/s |
| 19     | Straight four cells from back wall, with vision alignment | |
| 20     | Set motors to raw speed (20%)                             | |
| 21     | Drive forward at 200 mm/s                                 | |
| 22-40  | _Reserved_                                                | |

## Other Tasks (41-50)

| Number | Task Name                     | Description |
|--------|-------------------------------|-------------|
| 41     | Manual Control Chassis Speeds | Control the robot with provided chassis speeds (from [Feedback](Feedback-Topics)) |
| 42     | Idle                          | A task that does nothing. For testing. |
| 42-50  | _Reserved_                    | |

## Internal Tasks (128-255)

These tasks are used internally. Should not be set remotely.

| Number  | Task Name            | Description |
|---------|----------------------|-------------|
| 128-255 | _Internal_           | |
