# ADR-008: Camera placement and mounting (handheld gripper and Franka Hand)

- Date: 2026-11-25
- Status: active (TODO: validate with recorded images)

## Context
Both systems must have the same camera pose relative to TCP and F/T sensor (see ADR-007). On the Franka, the camera can realistically only be attached at the top, at the flange. For a useful view, the camera has to be low and behind the fingers. If it sits too far back, the Franka Hand obstructs the view and the two cameras no longer see the same scene.

## Options
1. Camera far back / high (close to the flange): the Franka Hand blocks the view; views differ between systems.
2. Camera low at the rear end of the gripper, shifted closer to the fingers.

## Decision
Option 2: a camera position that is expected to work on both systems. The camera is mounted directly below, at the rear end of the gripper, on both the handheld gripper and the Franka Hand. TODO: exact pose (mm) relative to TCP and sensor frame.

## Rationale
It is the only position found so far that avoids the Franka Hand in the field of view and keeps the view similar on both systems ("probably works", not yet verified).

## Consequences
- The camera is about 10 cm closer to the fingers than originally intended (TODO: exact value). Risk: minimum working distance, reduced field of view of the workspace, objects partly out of view. TODO: check against the ZED Mini datasheet (minimum depth range, FOV) and with test images.
- Two separate camera mounts are needed (handheld gripper, Franka) with an identical camera pose relative to TCP/sensor.
- TODO: compute and record camera–TCP–sensor transforms in `docs/calibration.md`.
