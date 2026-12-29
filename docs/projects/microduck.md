---
title: Build a Microduck | Assembly Guide and Robotics Course
description: Build a Radxa ZERO 3W robot duck in six stages, map all 15 servos and explore balance in three hands-on robotics labs.
---

# Build a Microduck

What has to happen before a robot duck can lift one foot? Build the legs, find out how five motors share the work on each side, then try shifting the duck’s weight without tipping it over.

![Microduck robots sitting side by side in different colors](../assets/images/microduck-squad.jpg)

*Microduck in different colors. Product photography by [Pollen Robotics](https://store.pollen-robotics.com/products/microduck).*

**Radxa ZERO 3W kit · 15 servos · 6 build stages · 3 practical labs**

[Start the build](#six-stages-from-loose-parts-to-standing) · [Explore the labs](#three-hands-on-robotics-labs)

## Six stages from loose parts to standing

Our workbench notes cover both legs and the hip assembly. The remaining stages follow the [47-step Radxa 3D guide](https://microduck-robot.com/zh-cn/tools/robot-duck-radxa-3d-assembly/). The photos show the design and range of motion. Use your kit’s diagrams for mounting and wiring.

<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,235px),1fr));gap:1.3rem;align-items:center" markdown="1">

<img src="../../assets/images/microduck-workbench.png" alt="Side view of the robot duck showing the neck, hip brackets and orange feet" style="width:100%;border-radius:12px" loading="lazy">

<div markdown="1">

### 01 · Label every servo

**Steps 1–3.** Set up the controller on the bench. [Assign each servo its ID](https://microduck-robot.com/zh-cn/tools/servo-driver-board-setup/), read it back and label the casing before fitting the brackets. Keep the battery out during mechanical assembly.

### 02 · Build the legs

**Steps 4–14.** Start with the left thigh. Add the shin, ankle and foot, then fit the [hip link in 3D](https://microduck-robot.com/zh-cn/tools/robot-duck-radxa-3d-assembly/#step-hipLinkL). Mirror the assembly on the right and fit the soft soles.

### 03 · Join the hips

**Steps 15–21.** Mount the two hip rotation motors on the base. Fit the orientation sensor, brackets and side-tilt motors before closing the hip assembly. Attach both legs and check that the soles sit parallel.

</div>
</div>

### Workbench notes

On our metal thigh plate, the opening was wider than the servo horn. Check the bearing against the horn and the plate separately before tightening anything. If the mounting holes do not line up, stop and check the fit.

Most leg screws in our build were **M2 × 6 mm**. We used an **M2.5** screw at the ankle. Check the thread and depth on your own bracket before choosing the length.

### Which motor moves which joint?

Left and right follow the duck’s point of view. When the duck faces you, its right leg is on your left.

<table>
<thead><tr><th>Joint motion</th><th>Duck’s left</th><th>Duck’s right</th></tr></thead>
<tbody>
<tr><td>Hip rotation</td><td>20</td><td>10</td></tr>
<tr><td>Hip side tilt</td><td>21</td><td>11</td></tr>
<tr><td>Hip forward and back</td><td>22</td><td>12</td></tr>
<tr><td>Knee bend</td><td>23</td><td>13</td></tr>
<tr><td>Ankle tilt</td><td>24</td><td>14</td></tr>
</tbody></table>

!!! warning "Check the controller before labeling the legs"
    The [Arduino UNO Q kit](https://microduck-robot.com/zh-cn/tools/robot-duck-3d-assembly/) swaps the left and right ID ranges. Use the map above only for the Radxa build.

<div style="display:grid;grid-template-columns:1fr 1fr;gap:12px;align-items:center">
<img loading="lazy" style="border-radius:10px;width:100%" src="../../assets/images/microduck-standing.jpg" alt="Cream Microduck standing in an office">
<img loading="lazy" style="border-radius:10px;width:100%" src="../../assets/images/microduck-sitting.jpg" alt="Cream Microduck sitting with bent knees">
</div>

*Standing and sitting. Compare the angle of the shins and the height of the hips in each pose.*

### 04 · Fit the body and neck

**Steps 22–28.** Install the rear support, battery contacts and power distribution board. Check cable clearance before closing the torso and thigh covers. Attach the neck and leave enough slack for it to bend.

### 05 · Give the duck an expressive face

**Steps 29–41.** Assemble the neck joints, fit the beak and attach the head. Mount the camera, distance sensor, Radxa board and expansion board. Check the speaker and sensor connections before closing the shell.

**Head and neck IDs** — 30 moves the neck forward and back, 31 nods, 32 turns the head, 33 tilts it sideways and 34 opens the beak.

### 06 · Check the first stance

**Steps 42–47.** Verify wiring against the kit diagram before installing the battery. Scan for all 15 servos and the orientation sensor (ID 200). Calibrate the neutral pose, verify the sensor responds in the correct direction and support the duck during its first stand.

## Three hands-on robotics labs

![A Microduck demonstration with a game controller](../assets/images/microduck-control.jpg)

### Lab 1 · Match a command to a joint

Support the torso and test one joint at a time within its calibrated limits. One student calls out the ID while a partner records the joint and direction. Compare your results with the map above.

### Lab 2 · Find a level stance

On a flat surface, check whether both heels touch down together. If one lifts, inspect the bracket and neutral position. Change one setting at a time and photograph the stance before and after.

### Lab 3 · Take the weight off one foot

With a spotter supporting the robot against falls, shift its weight toward the right foot. Try lifting the left foot slightly, then set it down. Switch sides. Review the video frame by frame to see when the sole clears the ground.

**Final project** — Film a supported stand, weight shift, foot lift and return. Submit the clip with your joint map and one adjustment that improved the motion.

---

Product photos by [Pollen Robotics](https://store.pollen-robotics.com/products/microduck). The [production robot](https://pollen-robotics.com/microduck/hardware/) uses different hardware from this Radxa kit. Assembly sequence and ID map adapted from [Microduck Robot’s interactive guide](https://microduck-robot.com/zh-cn/tools/robot-duck-radxa-3d-assembly/).
