# A robot that holds the camera in laparoscopic surgery

**Computer Aided Surgery and Medical Robotics, University of Girona · with Mireia Ferrer**

Stäubli TX-60 · VAL3

In laparoscopic surgery somebody has to hold the camera, sometimes for hours. We programmed an industrial robot to do it, in a simulated gallbladder operation with a styrofoam model.

<img src="images/robot_setup.jpg" alt="Stäubli TX-60 with the camera tool over a styrofoam model" width="360">

## The project in one page

We presented it with this infographic. You can also open it [as a PDF](docs/infographic.pdf), or read the [full report](docs/report.pdf): 24 pages with the tools, the calibration, each program explained, the tests and the conclusions.

<a href="docs/infographic.pdf"><img src="images/infographic.jpg" alt="Infographic of the project: introduction, objective, tools, block diagram, results and conclusions" width="620"></a>

## The difficulty

The camera enters the body through a small hole, and **that point cannot move**. So when the surgeon asks for "left", the robot cannot just move left. It has to rotate around the entry point (the trocar), and also change how deep the tool is.

Our solution was to work with more than one tool. `eina_camera` is the tip of the camera (223 mm) and we use it to go in and out. For the rotations we use a tool defined at the trocar. When the camera goes in or out, the distance from the robot to the trocar changes, so we defined three of them, one for each working depth: `eina_pivot_in`, `eina_pivot_mig` and `eina_pivot_out`.

## Movements

| Command | Effect |
|---|---|
| UP / DOWN | pitch, steps of 2° |
| LEFT / RIGHT | yaw, steps of 2° |
| IN / OUT | depth, steps of 20 mm |

`limit_seguretat.pgx` checks the angles **before** each movement, against four limit points that we recorded with the robot. If the order goes too far, the movement is not done, the program says which limit it was, and `refem_mov.pgx` undoes the change in the variables. If not, the forbidden movement would be added to the next one.

One mistake that took me time: in one of the axes the signs were the opposite of what I expected, so everything seemed to be out of the limits. I found it by printing the values.

## The simulated operation

Random movements did not make much sense, so we followed the camera of a gallbladder removal, step by step. This is the sequence that we explained in the presentation:

| Step | Order | Why |
|---|---|---|
| 1 | IN | general view, to orient ourselves |
| 2 | RIGHT | find the upper right quadrant (liver and gallbladder) |
| 3 | UP | the liver is a bit higher |
| 4 | RIGHT | finish framing the gallbladder |
| 5 | OUT | less zoom, more perspective |
| 6 | DOWN | check for fluid, instruments or anything out of place |
| 7 | LEFT | quick check outside the main area |
| 8 | IN | see small details, like ducts or vessels |
| 9 | LEFT | upper left quadrant (spleen and stomach) |
| 10 | UP | upper part of this quadrant |
| 11 | OUT | see more space again |
| 12 | RIGHT | back towards the liver and gallbladder |
| 13 | DOWN | last safety check |
| 14 | LEFT | back to the initial position |

In our presentation we had a slide for each part of the operation. [See them all (PDF)](docs/presentation.pdf).

<a href="docs/presentation.pdf"><img src="images/simulated_steps.jpg" alt="Six slides with what the camera would see in each step of the operation" width="760"></a>

*We made these images with AI, to show what the camera would see. They are not from a real patient, and the robot worked with a styrofoam model.*

After that, the program tries to go too far in the four directions, to show that the limits work.

## How the program works

<img src="images/block_diagram.svg" alt="Block diagram of the program: start, set variables, initial position, and a loop of 29 movements. Each movement is checked against the safe limits before the robot moves. If it goes too far, the program says which limit it was and waits." width="720">

Each box has the name of its file in [`val3`](val3), so you can follow the code with the diagram next to it. Start with `start.pgx`, and then `bucle_proves.pgx`.

Two details that are easy to miss:

- The orders are cleared after each movement (`reset_botons`). If not, "right" would still be active when we ask for "left", and the robot would do both.
- When a limit is reached, the camera goes back to the centre. In a real operation we would not do this. It is only to test the next limit from the same place.

You need Stäubli Robotics Suite to run it. This is the final version that we delivered. The comments in the code are in Catalan, and the report explains it in English.

It is a course project in a laboratory, not validated for clinical use.
