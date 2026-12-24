---
name: px4-ardupilot-sitl
description: Develops and tests drone autopilot changes in software-in-the-loop (SITL) for PX4 or ArduPilot before any flight - detects stack, version and airframe, runs scenarios in Gazebo or the built-in simulator, reads ULog or DataFlash logs for EKF, vibration, battery and failsafe events, diffs parameters with backups, and checks MAVLink or ROS 2 offboard setpoint rates and link-loss failsafes. Use when a user says "test this in SITL", "PX4 parameter change", "ArduPilot sim_vehicle", "analyze this flight log", "offboard mode", or "why did my drone failsafe".
---

# PX4 / ArduPilot SITL

Use for autopilot development and parameter tuning. Flight carries risk to people and property: everything runs in SITL first, and nothing is uploaded to a real vehicle (parameters, firmware, missions) without the user's explicit yes. Local aviation rules (e.g. FAA Part 107 in the US, EASA rules in the EU) apply to any real flight; remind the user of that, do not interpret them.

## Step 1: detect the stack

- PX4: repo with `Tools/`, `ROMFS/px4fmu_common/init.d/airframes/`; version `git describe --tags`. Airframe: `SYS_AUTOSTART` in the parameter file.
- ArduPilot: repo with `ArduCopter/`, `ArduPlane/`, `Rover/`, `Tools/autotest/sim_vehicle.py`; version from `git describe` or the firmware string in the log. Frame: `FRAME_CLASS` / `FRAME_TYPE` (Copter), or `Q_FRAME_CLASS` (QuadPlane).
Report stack, version, vehicle type and frame.

## Step 2: run SITL

- PX4: `make px4_sitl gz_x500` (Gazebo, PX4 v1.14+), `make px4_sitl gazebo-classic_iris` (older), or `make px4_sitl jmavsim`. Headless: prefix `HEADLESS=1`. Connect QGroundControl or MAVSDK on UDP 14550 / 14540.
- ArduPilot: `Tools/autotest/sim_vehicle.py -v ArduCopter -f quad --console --map` (`-v ArduPlane`, `-v Rover`; `-w` wipes parameters to defaults). Gazebo: `-f gazebo-iris` with the ardupilot_gazebo plugin.
Define the scenarios before running: takeoff, hover, mission, mode changes, and each failsafe the change touches (RC loss, GCS/data link loss, low battery, geofence, EKF failure). Inject failures with PX4's `failure` command (needs `SYS_FAILURE_EN=1`) or ArduPilot `SIM_*` parameters (e.g. `SIM_RC_FAIL 1`, `SIM_BATT_VOLTAGE`, `SIM_GPS_DISABLE 1`).

## Step 3: read logs for the failure window

- PX4 ULog (`.ulg`): `pip install pyulog`, then `ulog_info log.ulg`, `ulog_messages log.ulg` (logged warnings), `ulog2csv log.ulg -m vehicle_status,estimator_status_flags,battery_status,vehicle_imu_status`. PX4 Flight Review can plot it; uploading to the public review.px4.io server publishes the log, so ask first or run Flight Review locally.
- ArduPilot DataFlash (`.bin`): `mavlogdump.py --types MODE,ERR,EV,XKF4,VIBE,BAT,MSG log.bin` (pymavlink) or MAVExplorer; Mission Planner on Windows.
Report: mode changes with times, EKF status/innovations (PX4 `estimator_status`, ArduPilot `XKF4`), vibration (ArduPilot `VIBE` with clipping counts; PX4 accel clipping in `vehicle_imu_status`), battery voltage/current/remaining, failsafe and error events (ArduPilot `ERR` subsystem/code, PX4 `vehicle_status` failsafe flags), and GPS quality.

## Step 4: parameter changes

- Back up first: PX4 `param save /fs/microsd/backup.params` or export from QGroundControl; ArduPilot MAVProxy `param save backup.parm` or Mission Planner "Save to file".
- Change one group at a time (e.g. rate controller gains, then position controller), listing old and new values. Re-run the same SITL scenarios after each group.
- Diff: `diff <(sort old.params) <(sort new.params)`.

## Step 5: offboard / companion code

- PX4 offboard (MAVLink or ROS 2 via uXRCE-DDS: `MicroXRCEAgent udp4 -p 8888`, topics `/fmu/in/offboard_control_mode`, `/fmu/in/trajectory_setpoint`): setpoints and `OffboardControlMode` must stream at more than 2 Hz before and during offboard mode; on loss, PX4 waits `COM_OF_LOSS_T` then applies `COM_OBL_RC_ACT`. Measure the actual rate (`ros2 topic hz /fmu/in/trajectory_setpoint`).
- ArduPilot GUIDED mode (MAVLink `SET_POSITION_TARGET_LOCAL_NED` or DDS): check `GUID_TIMEOUT` and GCS failsafe (`FS_GCS_ENABLE`).
- Test link loss in SITL by killing the companion process and confirm the vehicle does what the user expects.

## Output

```
Stack: <PX4 v1.x / ArduCopter 4.x>  Vehicle: <type>  Frame: <airframe>  Simulator: <gz / gazebo-classic / jmavsim / SITL>

SITL scenarios:
| Scenario | Expected | Observed | Pass/Fail | Log |

Log findings (failure window): mode changes, EKF, vibration, battery, failsafes, with timestamps

Parameter diff:
| Parameter | Old | New | Reason |
Backup file: <path>

Pre-flight checklist (real vehicle, after user approval): firmware version matches SITL; parameters loaded and verified; calibrations (accel, compass, RC) current; failsafes set and tested in SITL; geofence; battery charged and failsafe thresholds; props off for bench tests; clear area and observers; legal requirements confirmed by the pilot.
```

## Common pitfalls

- Tuning in SITL and assuming the real vehicle behaves the same: SITL has no real vibration, motor lag or sensor noise; treat SITL as a check of logic and failsafes, not of final gains.
- Loading a full parameter file from another airframe or firmware version: parameter names and meanings change between releases.
- Offboard setpoints sent only once, or from a loop that stalls, triggering offboard loss.
- Forgetting to restore `SYS_FAILURE_EN` or `SIM_*` failure parameters after a test.
