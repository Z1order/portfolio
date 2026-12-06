title: VexDrive
kind: Other
status: In development
order: 7
tagline: The driving program for a VEX V5 robot. Push the sticks and the wheels move, and the buttons work the arm and claw.
platforms: VEX V5 robot
stack: C++, VEXcode V5
---

VexDrive is the program that lets a person drive a VEX V5 robot with the
controller. The robot has four wheel motors, two on each side, and each
stick on the controller runs one side. It also has an arm that lifts and a
claw that grabs things, and the buttons on top of the controller run those.
It is the first program any robot needs, because until it can drive, it
cannot do anything else.

## What it does

- **Tank drive.** The left stick drives the left wheels and the right stick
  drives the right wheels. Push both forward to go straight. Push one forward
  and one back and the robot spins in place.
- **Four motors act like two.** The two motors on each side are grouped
  together, so the program tells the whole left side to spin instead of
  talking to each motor one at a time.
- **It checks the sticks fifty times a second.** The program reads where each
  stick is, sends that speed to the wheels, waits a tiny moment, and does it
  again forever. That is fast enough that the robot feels like it is moving
  the instant you move your thumb.
- **An arm and a claw.** R1 lifts the arm and R2 lowers it. L1 and L2 open
  and close the claw. When you let go of a button, the arm stays where it is
  and the claw keeps its grip instead of flopping open.
- **Two versions.** The one on the robot right now is driving plus the arm
  and claw, so I can make sure everything works by hand first. The second version
  adds moves the robot does on its own, and I will switch to it when the
  robot is ready.
- **Autonomous moves.** The second version has two commands, `drive` and
  `turn`, so the robot can move by itself at the start of a match. You write
  something like `drive(24)` to go forward 24 inches or `turn(90)` to turn
  right 90 degrees. Driving measures how far the wheels have rolled, and
  turning uses a sensor that knows which way the robot is facing. Button A
  runs the routine for testing without a field switch.
- **It works at a match.** The second version is the competition kind, so
  when the robot is plugged into a field switch it only drives when the
  referee turns driver control on.

## The tricky part

The thing that is easy to get wrong is that the motors on the right side are
mounted backwards from the motors on the left. They are the same motors, just
flipped around to face the other way. So if you tell all four to spin
forward, the left wheels roll forward and the right wheels roll backward, and
the robot spins in a circle instead of driving. The fix is to tell the two
right motors that forward means the other way for them, and after that both
sticks push the robot the same direction.

The other hard part was getting the robot to stop in the right place on its
own. If you just tell it to go full speed until it has gone 24 inches, it
slides past the mark. So the autonomous code keeps asking one question: how
far am I from where I want to be? Far away, it gives lots of power. Close,
it gives a little. It also looks at how fast that gap is shrinking and
pushes back, like a brake, so it does not fly past. And if it stops just
short and sits there, a tiny extra nudge builds up until it finishes. That
is called PID, and it is three numbers you tune one at a time. I wrote a
table of what to change when the robot stops short, shoots past, or wiggles
back and forth at the end.

The arm had the same problem in a sneakier way. It uses two motors, one on
each side, and they face each other. If both spin the same way, they push
against each other, and the arm just hums and barely moves. So one of them
has to be flipped, the same fix as the wheels.

Every robot is built a little differently, so I also wrote down what to
change when it drives wrong. If it spins when both sticks go forward, one
side is flipped. If it drives backwards, all four are. And if it is way too
fast or too slow, the motors have a different coloured gear inside than mine
do, and the program needs to be told which colour it is.
