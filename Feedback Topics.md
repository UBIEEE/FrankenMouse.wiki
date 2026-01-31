## Input Topics (To Robot)

| Topic Name                | Data Type    | Size | BLE Char UUID                          | ROS2 Topic                     | CLI Impl? | Dashboard Impl? | V3 Impl? | V2 Impl? | Notes |
|---------------------------|--------------|------|----------------------------------------|--------------------------------|-----------|-----------------|----------|----------|-------|
| __Main:__ Task            | `uint8_t[2]` | 2    | `0000000A-8E22-4541-9D4C-21EDAE82ED19` | `/client/main/task`            | ❌ | ✅ | ✅ | ✅ | [Task](Tasks) to run, mouse start position (westOfGoal = 0, eastOfGoal = 1) |
| __Main:__ Client Ready    | `bool`       | 1    | `0000000B-8E22-4541-9D4C-21EDAE82ED19` | `/client/main/ready`           | ❌ | ✅ | ✅ | ✅ | Used as a signal to the MicroMouse to send all feedback data to the client |
| __Drive:__ PID            | `float[6]`   | 24   | `00000011-8E22-4541-9D4C-21EDAE82ED19` | `/client/drive/pid`            | ❌ | ✅ | ✅ | ✅ | Translational PID values, Rotational PID values |
| __Drive:__ Chassis Speeds | `float[2]`   | 8    | `00000012-8E22-4541-9D4C-21EDAE82ED19` | `/client/drive/chassis_speeds` | ❌ | ✅ | ✅ | ✅ | Linear velocity, Angular velocity |
| __Vision:__ Calibrate     | `bool`       | 1    | `00000007-8E22-4541-9D4C-21EDAE82ED19` | `/client/vision/calibrate`     | ❌ | ✅ | ✅ | ✅ | Signal to calibrate IR sensors |
| __Maze:__ Reset           | `bool`       | 1    | `00000014-8E22-4541-9D4C-21EDAE82ED19` | `/client/maze/reset`           | ❌ | ❌ | ❌ | ❌ | Signal to reset maze data |
| __Music:__ Play Song      | `uint8_t`    | 1    | `00000000-8E22-4541-9D4C-21EDAE82ED19` | `/client/music/song`           | ❌ | ✅ | ✅ | ✅ | [Song](Songs) to play |

## Output Topics (From Robot)

| Topic Name                | Data Type    | Size | BLE Char UUID                          | ROS2 Topic                     | CLI Impl? | Dashboard Impl? | V3 Impl? | V2 Impl? | Notes |
|---------------------------|--------------|------|----------------------------------------|--------------------------------|-----------|-----------------|----------|----------|-------|
| __Main:__ Task            | `uint8_t[2]` | 2    | `0000000A-8E22-4541-9D4C-21EDAE82ED19` | `/robot/main/task`             | ❌ | ✅ | ✅ | ✅ | [Task](Tasks) to run |
| __Main:__ Error Code      | `uint8_t`    | 1    | `0000000C-8E22-4541-9D4C-21EDAE82ED19` | `/robot/main/error_code`       | ❌ | ✅ | ✅ | ✅ | |
| __Drive:__ Motor Data     | `float[7]`   | 28   | `0000000F-8E22-4541-9D4C-21EDAE82ED19` | `/robot/drive/motors`          | ❌ | ✅ | ✅ | ✅ | L Pos, L Vel, R Pos, R Vel, X Pos, Y Pos, Theta |
| __Drive:__ IMU Data       | `float[6]`   | 24   | `00000010-8E22-4541-9D4C-21EDAE82ED19` | `/robot/drive/imu`             | ❌ | ✅ | ✅ | ✅ | X Vel, Y Vel, Z Vel, X Accel, Y Accel, Z Accel |
| __Drive:__ PID            | `float[6]`   | 24   | `00000011-8E22-4541-9D4C-21EDAE82ED19` | `/robot/drive/pid`             | ❌ | ✅ | ✅ | ✅ | Translational PID values, Rotational PID values |
| __Drive:__ Chassis Speeds | `float[2]`   | 8    | `00000012-8E22-4541-9D4C-21EDAE82ED19` | `/robot/drive/chassis_speeds`  | ❌ | ✅ | ✅ | ✅ | Linear velocity, Angular velocity |
| __Vision:__ Raw Readings  | `float[4]`   | 16   | `00000005-8E22-4541-9D4C-21EDAE82ED19` | `/robot/vision/raw_readings`   | ❌ | ✅ | ✅ | ✅ | Raw sensor readings from the 4 ir sensors (right to left) |
| __Vision:__ Distances     | `float[4]`   | 16   | `00000006-8E22-4541-9D4C-21EDAE82ED19` | `/robot/vision/distances`      | ❌ | ✅ | ✅ | ✅ | Calculated distances from the 4 ir sensors (right to left) |
| __Vision:__ Calibrate     | `bool`       | 1    | `00000007-8E22-4541-9D4C-21EDAE82ED19` | `/robot/vision/calibrate`      | ❌ | ✅ | ✅ | ✅ | Is calibrated |
| __Maze:__ Cell            | `uint8_t[2]` | 1    | `00000015-8E22-4541-9D4C-21EDAE82ED19` | `/robot/maze/cell`             | ❌ | ❌ | ❌ | ❌ | Cell position, cell data |
| __Maze:__ Mouse Position  | `uint8_t`    | 1    | `00000016-8E22-4541-9D4C-21EDAE82ED19` | `/robot/maze/mouse_pos`        | ❌ | ❌ | ❌ | ❌ | Mouse position in the maze |
| __Music:__ Is Playing     | `bool`       | 1    | `00000001-8E22-4541-9D4C-21EDAE82ED19` | `/robot/music/is_playing`      | ❌ | ✅ | ✅ | ✅ | |





## BLE Services

| Service Name | UUID                                   |
|--------------|----------------------------------------|
| Music        | `00000000-CC7A-482A-984A-7F2ED5B3E58F` | 
| Vision       | `00000001-CC7A-482A-984A-7F2ED5B3E58F` |
| Main         | `00000002-CC7A-482A-984A-7F2ED5B3E58F` |
| Drive        | `00000003-CC7A-482A-984A-7F2ED5B3E58F` |
| Maze         | `00000004-CC7A-482A-984A-7F2ED5B3E58F` |

## BLE Characteristics

### Music (0000-0004)

| Char Name      | UUID                                   | Properties     | Data Type      | Size |
|----------------|----------------------------------------|----------------|----------------|------|
| Play Song      | `00000000-8E22-4541-9D4C-21EDAE82ED19` | Write          | `uint8_t`      | 1    |
| Is Playing     | `00000001-8E22-4541-9D4C-21EDAE82ED19` | Notify         | `bool`         | 1    |
|                | `00000002-8E22-4541-9D4C-21EDAE82ED19` |                |                |      |
|                | `00000003-8E22-4541-9D4C-21EDAE82ED19` |                |                |      |
|                | `00000004-8E22-4541-9D4C-21EDAE82ED19` |                |                |      |

### Vision (0005-0009)

| Char Name      | UUID                                   | Properties     | Data Type      | Size |
|----------------|----------------------------------------|----------------|----------------|------|
| Raw Readings   | `00000005-8E22-4541-9D4C-21EDAE82ED19` | Notify         | `float[4]`     | 16   |
| Distances      | `00000006-8E22-4541-9D4C-21EDAE82ED19` | Notify         | `float[4]`     | 16   |
| Calibrate      | `00000007-8E22-4541-9D4C-21EDAE82ED19` | Write & Notify | `bool`         | 1    |
|                | `00000008-8E22-4541-9D4C-21EDAE82ED19` |                |                |      |
|                | `00000009-8E22-4541-9D4C-21EDAE82ED19` |                |                |      |

### Main (000A-000E)

| Char Name      | UUID                                   | Properties     | Data Type      | Size |
|----------------|----------------------------------------|----------------|----------------|------|
| Task           | `0000000A-8E22-4541-9D4C-21EDAE82ED19` | Write & Notify | `uint8_t[2]`   | 2    |
| Client Ready   | `0000000B-8E22-4541-9D4C-21EDAE82ED19` | Write          | `bool`         | 1    |
| Error Code     | `0000000C-8E22-4541-9D4C-21EDAE82ED19` | Notify         | `uint8_t`      | 1    |
|                | `0000000D-8E22-4541-9D4C-21EDAE82ED19` |                |                |      |
|                | `0000000E-8E22-4541-9D4C-21EDAE82ED19` |                |                |      |

### Drive (000F-0013)

| Char Name      | UUID                                   | Properties     | Data Type      | Size |
|----------------|----------------------------------------|----------------|----------------|------|
| Motor Data     | `0000000F-8E22-4541-9D4C-21EDAE82ED19` | Notify         | `float[7]`     | 28   |
| IMU Data       | `00000010-8E22-4541-9D4C-21EDAE82ED19` | Notify         | `float[6]`     | 24   |
| PID            | `00000011-8E22-4541-9D4C-21EDAE82ED19` | Write & Notify | `float[6]`     | 24   |
| Chassis Speeds | `00000012-8E22-4541-9D4C-21EDAE82ED19` | Write & Notify | `float[2]`     | 8    |
|                | `00000013-8E22-4541-9D4C-21EDAE82ED19` |                |                |      |

### Maze (0014-0018)

| Char Name      | UUID                                   | Properties     | Data Type      | Size |
|----------------|----------------------------------------|----------------|----------------|------|
| Reset          | `00000014-8E22-4541-9D4C-21EDAE82ED19` | Write          | `bool`         | 1    |
| Cell           | `00000015-8E22-4541-9D4C-21EDAE82ED19` | Notify         | `uint8_t[2]`   | 2    |
| Mouse Pos      | `00000016-8E22-4541-9D4C-21EDAE82ED19` | Notify         | `uint8_t`      | 1    |
|                | `00000017-8E22-4541-9D4C-21EDAE82ED19` |                |                |      |
|                | `00000018-8E22-4541-9D4C-21EDAE82ED19` |                |                |      |
