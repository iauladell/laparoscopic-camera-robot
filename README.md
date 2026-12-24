# A robot that holds the camera in laparoscopic surgery

**Computer Aided Surgery and Medical Robotics, University of Girona · with Mireia Ferrer**

Stäubli TX-60 · VAL3

In laparoscopic surgery somebody has to hold the camera, sometimes for hours. We programmed an industrial robot to do it, in a simulated gallbladder operation with a styrofoam model.

<img src="images/robot_setup.jpg" alt="Stäubli TX-60 with the camera tool over a styrofoam model" width="360">

## The project in one page

We presented it with this infographic. You can also open it [as a PDF](docs/infographic.pdf), or read the [full report](docs/report.pdf) (24 pages, with the code explained).

<a href="docs/infographic.pdf"><img src="images/infographic.jpg" alt="Infographic of the project: introduction, objective, tools, block diagram, results and conclusions" width="620"></a>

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

## The simulated operation

Random movements did not make much sense, so we followed the camera of a gallbladder removal, step by step. This is the sequence that we explained in the presentation:

| Step | What the camera does |
|---|---|
| 1 and 2 | Enters and turns 2° right, to find the upper right quadrant |
| 3 | Tilts up 2°, for a better view of the liver |
| 4 | Turns 2° more to the right, to frame the gallbladder |
| 5 and 6 | Tilts down 2°, to check for fluid, instruments or anything out of place |
| 7 to 9 | Looks at the upper left quadrant (spleen and stomach) |
| 10 | Turns 2° to see the upper part of this quadrant |
| 11 to 14 | Explores and goes back to the starting position |

## Where to start

`val3/start.pgx` → `inici_variables` → `anem_pos_ini` → `bucle_proves` (main loop) → `acabar_operacio`

You need Stäubli Robotics Suite to run it. This is the final version, with all the limits.

It is a course project in a laboratory, not validated for clinical use.
