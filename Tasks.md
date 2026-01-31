## No Task (0)

| Number | Task Name              | Description |
|--------|------------------------|-------------|
| 0      | Stopped                | Do Nothing |

## Maze Tasks (1-10)

| Number | Task Name              | Description |
|--------|------------------------|-------------|
| 1      | Maze Search            | Search to the center of the maze, then back to the start |
| 2      | Maze Slow Solve        | Solve the maze with the same control method as Search Mode using previous search data |
| 3      | Maze Fast Solve        | Solve the maze as fast as possible using previous search data |
| 4-10   | _Reserved_             ||

## Test Drive Tasks (11-20)

| Number | Task Name                                 | Description |
|--------|-------------------------------------------|-------------|
| 11     | Test Drive Straight                       | Drive straight for 2 cell lengths |
| 12     | Test Drive Left Turn                      | Make a left turn |
| 13     | Test Drive Right Turn                     | Make a right turn |
| 14     | Test Drive 180˚ Turn                      | Turn 180 degrees in place |
| 15     | Test Gyro                                 | Maintain a rotational velocity of 0 deg/s using the gyro |
| 16     | Test Drive Straight with Vision Alignment | Drive straight while staying centered between maze walls |
| 17-20  | _Reserved_                                | |

## Manual Control Tasks (21-30)

| Number | Task Name                     | Description |
|--------|-------------------------------|-------------|
| 21     | Manual Control Chassis Speeds | Control the robot with provided chassis speeds (from [Feedback](Feedback-Topics)) |
| 22-30  | _Reserved_                    | |

## Other (128-255)

These tasks are used internally. Should not be set remotely.

| Number  | Task Name            | Description |
|---------|----------------------|-------------|
| 128-255 | _Internal_           | |
