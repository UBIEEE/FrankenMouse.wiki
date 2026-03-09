## Input Topics (To Robot)

| Topic Name                | Data Type     | Size | BLE Char UUID                          | ROS2 Topic                     | CLI Impl? | Dashboard Impl? | V3 Impl? | V2 Impl? | Notes |
|---------------------------|---------------|------|----------------------------------------|--------------------------------|-----------|-----------------|----------|----------|-------|
| __Main:__ Task            | `Task`+`bool` | 2    | `00000000-8E22-4541-9D4C-21EDAE82ED19` | `/client/main/task`            | ✅ | ✅ | ✅ | ✅ | [Task](Tasks) to run and mouse start side (westOfGoal = 0, eastOfGoal = 1) |
| __Main:__ Command         | `Command`     | 1    | `00000001-8E22-4541-9D4C-21EDAE82ED19` | `/client/main/command`         | ✅ | ✅ | ✅ | ✅ | [Command](Commands) to run on the robot (simple stuff, usually instant. Longer things should be tasks) |
| __Main:__ Song            | `Song`        | 1    | `00000003-8E22-4541-9D4C-21EDAE82ED19` | `/client/main/song`            | ✅ | ✅ | ✅ | ✅ | [Song](Songs) to play |
| __Drive:__ PID            | `float[6]`    | 24   | `00000011-8E22-4541-9D4C-21EDAE82ED19` | `/client/drive/pid`            | ✅ | ✅ | ✅ | ✅ | Translational PID values, Rotational PID values. If individual values are -1, they are ignored |
| __Drive:__ Chassis Speeds | `float[2]`    | 8    | `00000012-8E22-4541-9D4C-21EDAE82ED19` | `/client/drive/chassis_speeds` | ✅ | ✅ | ✅ | ✅ | Linear velocity, Angular velocity |

## Output Topics (From Robot)

| Topic Name                | Data Type                 | Size | BLE Char UUID                          | ROS2 Topic                     | CLI Impl? | Dashboard Impl? | V3 Impl? | V2 Impl? | Notes |
|---------------------------|---------------------------|------|----------------------------------------|--------------------------------|-----------|-----------------|----------|----------|-------|
| __Main:__ Task            | `Task`+`bool`             | 2    | `00000000-8E22-4541-9D4C-21EDAE82ED19` | `/robot/main/task`             | ✅ | ✅ | ✅ | ✅ | [Task](Tasks) to run, mouse start side |
| __Main:__ Error Code      | `int`+`uint8_t`+`uint8_t` | 6    | `00000002-8E22-4541-9D4C-21EDAE82ED19` | `/robot/main/error`            | ✅ | ✅ | ✅ | ✅ | Timestamp of error, [Error Category](Errors), [Error Code](Errors) |
| __Main:__ Song            | `Song`                    | 1    | `00000003-8E22-4541-9D4C-21EDAE82ED19` | `/robot/main/song`             | ✅ | ✅ | ✅ | ✅ | [Song](Songs) that is currently playing |
| __Main:__ Status          | `StatusTopic`+`uint8_t`   | 2    | `00000004-8E22-4541-9D4C-21EDAE82ED19` | `/robot/main/status`           | ✅ | ✅ | ✅ | ✅ | [Status Topic](Status Topics), status value |
| __Main:__ Battery Voltage | `float`                   | 4    | `00000005-8E22-4541-9D4C-21EDAE82ED19` | `/robot/main/battery_voltage`  | 
| __Vision:__ Raw Readings  | `float[4]`                | 16   | `0000000A-8E22-4541-9D4C-21EDAE82ED19` | `/robot/vision/raw_readings`   | ✅ | ✅ | ✅ | ✅ | Raw sensor readings from the 4 ir sensors (right to left) |
| __Vision:__ Distances     | `float[4]`                | 16   | `0000000B-8E22-4541-9D4C-21EDAE82ED19` | `/robot/vision/distances`      | ✅ | ✅ | ✅ | ✅ | Calculated distances from the 4 ir sensors (right to left) |
| __Vision:__ Calibrate     | `bool`                    | 1    | `0000000C-8E22-4541-9D4C-21EDAE82ED19` | `/robot/vision/is_calibrated`  | ✅ | ✅ | ✅ | ✅ | Is calibrated |
| __Drive:__ Motor Data     | `float`,`float`,`int`,`float`,`float`,`int` | 28   | `0000000F-8E22-4541-9D4C-21EDAE82ED19` | `/robot/drive/motors`          | ✅ | ✅ | ✅ | ✅ | L Pos, L Vel, L Enc, R Pos, R Vel, R Enc |
| __Drive:__ IMU Data       | `float[6]`                | 24   | `00000010-8E22-4541-9D4C-21EDAE82ED19` | `/robot/drive/imu`             | ✅ | ✅ | ✅ | ✅ | X Vel, Y Vel, Z Vel, X Accel, Y Accel, Z Accel |
| __Drive:__ PID            | `float[6]`                | 24   | `00000011-8E22-4541-9D4C-21EDAE82ED19` | `/robot/drive/pid`             | ✅ | ✅ | ✅ | ✅ | Translational PID values, Rotational PID values |
| __Drive:__ Chassis Speeds | `float[2]`                | 8    | `00000012-8E22-4541-9D4C-21EDAE82ED19` | `/robot/drive/chassis_speeds`  | ✅ | ✅ | ✅ | ✅ | Linear velocity, Angular velocity |
| __Maze:__ Cell            | `Coordinate`+`Cell`       | 2    | `00000015-8E22-4541-9D4C-21EDAE82ED19` | `/robot/maze/cell`             | ✅ | ✅ | ✅ | ✅ | Cell position, cell data. Sending a position of -1 tells the client to clear all previous sent maze data |
| __Maze:__ Coordinates     | `Coordinate`              | 1    | `00000016-8E22-4541-9D4C-21EDAE82ED19` | `/robot/maze/coordinates`      | ✅ | ✅ | ✅ | ✅ | Maze coordinates of the robot |

## Simulation - Input Topics (To Robot)

| Topic Name                | ROS2 Topic                       | Notes |
|---------------------------|----------------------------------|-------|
| __Vision:__ IR Readings   | `/simulation/vision/ir_readings` | Simulated IR sensor readings (4 floats) |
| __Buttons:__ Button 1     | `/simulation/buttons/button_1`   | Simulated button 1 state (pressed or not) |
| __Buttons:__ Button 2     | `/simulation/buttons/button_2`   | Simulated button 2 state (pressed or not) |

## Simulation - Output Topics (From Robot)

| Topic Name                | ROS2 Topic                       | Notes |
|---------------------------|----------------------------------|-------|
| __Drive:__ Velocities     | `/simulation/drive/cmd_vel`      | Desired robot velocities for simulation (geometry_msgs/msg/Twist) |

## BLE Services

| Service Name | UUID                                   |
|--------------|----------------------------------------|
| Main         | `00000000-CC7A-482A-984A-7F2ED5B3E58F` | 
| Vision       | `00000001-CC7A-482A-984A-7F2ED5B3E58F` |
| Drive        | `00000002-CC7A-482A-984A-7F2ED5B3E58F` |
| Maze         | `00000003-CC7A-482A-984A-7F2ED5B3E58F` |
| Main 2       | `00000004-CC7A-482A-984A-7F2ED5B3E58F` | 

## BLE Characteristics

### Main (0000-0009)

| Char Name       | UUID                                   | Properties     | Data Type      | Size |
|-----------------|----------------------------------------|----------------|----------------|------|
| Task            | `00000000-8E22-4541-9D4C-21EDAE82ED19` | Write & Notify | `uint8_t[2]`   | 2    |
| Command         | `00000001-8E22-4541-9D4C-21EDAE82ED19` | Write          | `uint8_t`      | 1    |
| Error           | `00000002-8E22-4541-9D4C-21EDAE82ED19` | Notify         | `uint8_t[6]`   | 6    |
| Song            | `00000003-8E22-4541-9D4C-21EDAE82ED19` | Write & Notify | `uint8_t`      | 1    |
| Status          | `00000004-8E22-4541-9D4C-21EDAE82ED19` | Notify         | `uint8_t[2]`   | 2    |
| Battery Voltage | `00000005-8E22-4541-9D4C-21EDAE82ED19` | Notify         | `float`        | 4    |
|                 | `00000006-8E22-4541-9D4C-21EDAE82ED19` |                |                |      |
|                 | `00000007-8E22-4541-9D4C-21EDAE82ED19` |                |                |      |
|                 | `00000008-8E22-4541-9D4C-21EDAE82ED19` |                |                |      |
|                 | `00000009-8E22-4541-9D4C-21EDAE82ED19` |                |                |      |

### Vision (000A-000E)

| Char Name      | UUID                                   | Properties     | Data Type      | Size |
|----------------|----------------------------------------|----------------|----------------|------|
| Raw Readings   | `0000000A-8E22-4541-9D4C-21EDAE82ED19` | Notify         | `float[4]`     | 16   |
| Distances      | `0000000B-8E22-4541-9D4C-21EDAE82ED19` | Notify         | `float[4]`     | 16   |
|                | `0000000C-8E22-4541-9D4C-21EDAE82ED19` |                |                |      |
|                | `0000000D-8E22-4541-9D4C-21EDAE82ED19` |                |                |      |
|                | `0000000E-8E22-4541-9D4C-21EDAE82ED19` |                |                |      |

### Drive (000F-0013)

| Char Name      | UUID                                   | Properties     | Data Type      | Size |
|----------------|----------------------------------------|----------------|----------------|------|
| Motor Data     | `0000000F-8E22-4541-9D4C-21EDAE82ED19` | Notify         | `float`,`float`,`int`,`float`,`float`,`int` | 24   |
| IMU Data       | `00000010-8E22-4541-9D4C-21EDAE82ED19` | Notify         | `float[6]`     | 24   |
| PID            | `00000011-8E22-4541-9D4C-21EDAE82ED19` | Write & Notify | `float[6]`     | 24   |
| Chassis Speeds | `00000012-8E22-4541-9D4C-21EDAE82ED19` | Write & Notify | `float[2]`     | 8    |
|                | `00000013-8E22-4541-9D4C-21EDAE82ED19` |                |                |      |

### Maze (0014-0018)

| Char Name      | UUID                                   | Properties     | Data Type      | Size |
|----------------|----------------------------------------|----------------|----------------|------|
| Cell           | `00000014-8E22-4541-9D4C-21EDAE82ED19` | Notify         | `uint8_t[2]`   | 2    |
| Mouse Pos      | `00000015-8E22-4541-9D4C-21EDAE82ED19` | Notify         | `uint8_t`      | 1    |
|                | `00000016-8E22-4541-9D4C-21EDAE82ED19` |                |                |      |
|                | `00000017-8E22-4541-9D4C-21EDAE82ED19` |                |                |      |
|                | `00000018-8E22-4541-9D4C-21EDAE82ED19` |                |                |      |
