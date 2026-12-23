# CLAUDE.md

BlimpSwarm is the Arduino/ESP32 firmware of MochiSwarm, a testbed of small robotic blimps
(ICRA 2025, DOI 10.1109/ICRA55743.2025.11127424, arXiv 2503.03077).

## Architecture
- `src/robot/`: `FullBicopter` (two servos, two rotors; height and yaw feedback, control allocation),
  `Differential` (one servo for both rotors), `RawBicopter` (no feedback), `SBlimp`, `CustomBicopter`.
- `src/state/nicla/`: state machine `ManualState`, `LevyWalk` (search), `MoveToGoal`, `ChargeGoal`.
- `src/sense/`: barometer (BMP390), IMU (BNO085), battery, ultrasonic, Nicla Vision over IBus.
- `src/comm/`: ESP-NOW commands and preferences. `src/util/ParamManager` stores them in NVS.
- `examples/`: one sketch per robot or test; `MultiRobotBicopter` is the one named in the paper.
- The ground station is in LehighBlimpGroup/SwarmBase, the camera program in
  LehighBlimpGroup/Blob-detection-and-Tracking.

## Build for the board
XIAO ESP32S3, Arduino core 2.0.x, libraries ESP32Servo, IBusBM, Adafruit BMP3XX and
SparkFun BNO08x. Nine sketches include `util/Print.h`, which is now in `extras/deprecated/util`.

## Docker (replication, no board needed)
- `Dockerfile`: compiles the unmodified sketches and `src/` for the PC and flies them on a
  simulated blimp (`docker/sitl`). `docker build -t blimpswarm:demo . && docker run --rm blimpswarm:demo`
- `docker/patches/`: two small optional corrections; run with `-e SITL_BIN=/opt/sitl_patched`.
- `docker/Dockerfile.firmware`: compiles every sketch with arduino-cli.
- The simulated blimp and camera are a stand-in. Its mass, inertia and drag are assumptions;
  the paper gives none. It does not reproduce the flight results of the paper.
- Motor numbers: motor1 on the board is pin D10, which the code calls `THRUST2`. The simulator is wired by the board labels; `-e WIRING=numbers` pairs motors by the code names (P1 then fails).
