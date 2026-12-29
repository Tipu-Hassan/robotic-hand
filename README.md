# Motorized robotic hand

A 3D printed robotic hand whose fingers are pulled by servo-driven strings that work like tendons, with rubber bands acting as ligaments to spring each joint back.

Built by a team of three as the optional harder challenge in a grade 12 robotics course, November 10 to December 18, 2025. The brief was an anatomically accurate hand that could hold a 250 g ball.

![The assembled robotic hand and forearm with its cover off](images/assembled-arm.webp)

## My part

- **Project lead:** managed the CAD work across the team, set design direction and kept us on track for the deadline.
- **CAD (Autodesk Fusion 360):** the forearm, which holds the hand on a skateboard bearing and houses the servos, plus the base of the arm and the PCB housing.
- **PCB (EasyEDA):** a Raspberry Pi Pico shield that powers and drives the servos.

## The servo shield

Running the servos from a breadboard made them stall. A perfboard test showed that current and wire size were the problem, so I designed a Pico shield with:

- thick power traces and a ground plane
- decoupling capacitors for each servo and a bulk capacitor
- a pull-down resistor on each servo's signal line

After a second revision and DRC and DFM checks, the boards worked first time and drove every servo at once with no stalling.

![The Raspberry Pi Pico servo shield in its 3D printed housing](images/pico-servo-shield.webp)

## Results

- The finished hand could wave and play rock paper scissors.
- The servo count went from 7 to 6 to fit the timeline.
- Splitting the palm's gear section into its own part fixed joints that snapped when printed upright.
- The wrist didn't work in the end, because a heated insert went in misaligned during assembly.

## Built with

Raspberry Pi Pico, 6 servos, string tendons, Autodesk Fusion 360, EasyEDA, 3D printing
