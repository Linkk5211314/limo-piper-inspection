# Mobile manipulator for power-room inspection (LIMO + Piper)

Internship project at NIO, 2026. A Piper 6-axis arm mounted on an AgileX LIMO mobile base, with an Orbbec Gemini 336L camera on the wrist, finds ArUco markers on an electrical cabinet and presses buttons, lights up screens and inspects them.
Built and tested in ROS 2 + Gazebo; the camera's ArUco accuracy was measured on real hardware. **Final button-press error went from over 20 mm to under 5 mm.**

<p align="center">
  <img src="media/system_demo.gif" width="400" alt="Full task run in simulation, 4x speed">
  <br><em>A full run in simulation at 4× speed: Gazebo view (top) and wrist camera (bottom). <a href="media/system_demo.mp4">Full video (78 s)</a></em>
</p>

## System

```mermaid
flowchart LR
    A[Wrist camera<br/>Gemini 336L] --> B[ArUco detection<br/>ros2_aruco]
    B --> C[Marker pose in base frame<br/>eye-in-hand calibration]
    C --> D[Phase 1: RRTConnect<br/>to 8 cm in front]
    D --> E[Phase 2: Cartesian<br/>3 cm pre-point → target]
    E --> F[Press / dwell 2 s<br/>then return home]
```

<p align="center">
  <img src="media/sim_gazebo.jpg" width="640" alt="LIMO with Piper arm in Gazebo and RViz">
  <br><em>LIMO + Piper simulation in Ignition Gazebo and RViz</em>
</p>

- **Robot model**: a combined URDF of the LIMO base, the Piper arm, a wrist camera mount and the camera, with collision bodies for the base, arm mount and pan-tilt mount so that MoveIt 2 plans around the vehicle.
- **Simulated camera**: Gazebo camera plugin matched to the Gemini 336L (1280×800, 90° × 64° field of view), about 26 fps.
- **Hand-eye calibration in simulation**: easy_handeye2 with ros2_aruco on an ArUco board, followed by the same eye-in-hand chain on hardware.

<p align="center">
  <img src="media/sim_handeye.jpg" width="640" alt="Hand-eye calibration in RViz">
  <br><em>Eye-in-hand calibration with an ArUco board in simulation</em>
</p>

## Motion planning

The cabinet tasks need the gripper to arrive straight in front of a small target. Planners were compared step by step:

| Problem | What was tried | Result |
|---|---|---|
| Planning took up to 60 s | BiTRRT → RRTConnect, tighter attempts and time | 3–6 s |
| Cartesian path from home failed (0.7% of path) | 36 cm path crossed a singular region; RRTConnect to 8 cm first, then Cartesian | 100% success |
| Wrist joint spun a full turn | IK picked a distant solution; z-axis orientation constraint of 0.5 rad on the RRTConnect goal | Phase 2 from 7 s to 1 s |
| PILZ LIN rejected the move | Straight line crosses a singularity over 36 cm | Kept for short moves only |
| Lower screen unreachable by Cartesian | Rotated the viewing pose 20° about the tool axis, shorter approach | Works for any cabinet yaw |

Final strategy: **RRTConnect (or CHOMP) to a pre-point 8 cm in front, then a Cartesian approach to 3 cm and the target**, a 2 s dwell, and RRTConnect back home. One button press takes about 15–30 s in total.

Tasks implemented: pressing a button, lighting up a screen, and inspecting the upper and lower screens for 5 s each.

## Camera accuracy on real hardware

| | |
|---|---|
| <img src="media/aruco_setup.jpg" width="330"><br><em>Distance test: 50 mm ArUco marker at 50–300 mm</em> | <img src="media/fov_setup.jpg" width="330"><br><em>Field-of-view test: marker moved sideways in 20 mm steps</em> |
| <img src="media/aruco_detection.jpg" width="330"><br><em>Detected marker pose and off-axis angle</em> | |

- **Distance test** (100 samples per distance, 95th percentile error):
  - 50–200 mm: X and Y within 0.15 mm, Z within 0.10–0.16 mm.
  - 300 mm: Z error rises to 0.53 mm, so 300 mm is the edge of the useful range.
  - Z reads a constant 2–4 mm long because the camera reports from its optical centre, not its front glass; this is a fixed offset that calibration removes.
- **Field-of-view edge test**: moving the marker sideways up to about 38° off-axis, X readings stay within 0.5–2.0 mm of the nominal shift, with repeatability (95th percentile) under 0.07 mm.

<p align="center">
  <img src="media/camera_mount.png" width="760" alt="Wrist camera mount iterations">
  <br><em>Wrist camera mount for the Piper arm, three iterations (3D printed)</em>
</p>

---

Tools: ROS 2 Humble, Ignition Gazebo 6, MoveIt 2 (RRTConnect, BiTRRT, CHOMP, PILZ, Cartesian), URDF / Xacro, OpenCV ArUco, easy_handeye2, Orbbec Gemini 336L.
