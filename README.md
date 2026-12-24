# A robot that holds the camera in laparoscopic surgery

**Computer Aided Surgery and Medical Robotics, University of Girona · with Mireia Ferrer**

Stäubli TX-60 · VAL3

In laparoscopic surgery somebody has to hold the camera, sometimes for hours. We programmed an industrial robot to do it, in a simulated gallbladder operation with a styrofoam model.

<img src="images/robot_setup.jpg" alt="Stäubli TX-60 with the camera tool over a styrofoam model" width="360">

## The difficulty

The camera enters the body through a small hole, and **that point cannot move**. So when the surgeon asks for "left", the robot cannot just move left. It has to rotate around the entry point (the trocar), and also change how deep the tool is.

Our solution was to define the tool from the pivot point. With a tool of 223 mm, we recalculate the distance from the flange to the trocar each time that the depth changes, and every rotation is done around that point.

## Movements

| Command | Effect |
|---|---|
| UP / DOWN | pitch, steps of 2° |
| LEFT / RIGHT | yaw, steps of 2° |
| IN / OUT | depth, steps of 20 mm |

`limit_seguretat.pgx` checks the limits of depth and angles **before** each movement. If the order goes too far, the robot stays at the limit and says so.

## Where to start

`val3/start.pgx` → `inici_variables` → `anem_pos_ini` → `bucle_proves` (main loop) → `acabar_operacio`

You need Stäubli Robotics Suite to run it. This is the final version, with all the limits.

It is a course project in a laboratory, not validated for clinical use.
