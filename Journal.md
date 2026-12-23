# The Starting Info

Title: The Journey of Building D.U.M.E.R - E \
Author: EDM \
Description: The in depth story, journaled step by step, of how I turned D.U.M.E.R - E from a dumb idea to a dumber reality, in the best way possible. \
Project Description: D.U.M.E.R - E is a robotic arm with four degrees of freedom, as well as an articulating wrist, powered by the ESP-32 to become an unusual desktop companion. \
Date Started: 20/12/2026

# 21/12/2026, 00:02: The Plan
The goal of this session was to fully plan out my vision for what this robot will actually look like. This way when I start CAD, I will have a clear vision as to what I'm making, and then I can focus on making it accurate and simply adjusting as needed.

I decided the following specs of the robot:
- It will be able to fully extend horizontally to a length of 30cm, from the Shoulder to the tip of the Gripper
- The main joints will use MG996Rs, which are medium torque servo motors. The joints in the hand, like the Wrist and Gripper, will use MG90s, which are weaker but more importantly lighter
- There will be a basement below the actual arm of the robot which will house all the main circuitry, like the custom PCB for power, the ESP32, and the wire slack
- The rough dimensions of the robot, likely to be adjusted in CAD as I start to get a better idea of what this looks like in three dimensions

<img width="500" height="667" alt="image" src="https://github.com/user-attachments/assets/5b51fdd9-94d2-4aad-b778-74c8294b8581" />

As noticed in the corner, I also calculated a very rough ABSOLUTE MAXIMUM carrying capacity of the robot arm. This estimation was done with the help of Gemini, who estimated the weight of the components and filament. According to the estimates, the maximum carrying capacity of my robot arm when it is fully horizontally extended to 30cm will be ~108g. This is much better than expected, as this means the arm could probably carry around 200 to 300 grams depending on its actual extension.

Time Spent: ~2h

# 22/12/2026, 14:18: The Basement
The goal of this session was to create a rough plan the CAD design for the basement of the robot arm. This is the part of the robot arm that will house all of the main circuitry, including the ESP32 brain, the custom PCB, all of the excess wiring and any other loose ends involved in this project. 

The first thing I did was I drew a quick sketch as to what I was going to be making in Fusion 360. 

<img height="300" alt="image" src="https://github.com/user-attachments/assets/901f6890-cb7c-469d-a1dd-7726e38e1a51" />

Having never had done CAD before, this was a huge learning experience for me. I did some research on how to do the basics of CAD design, like the process of drawing your sketch and extruding to make your 3D shape. Once I figured out how to do these basic functions, I was able to make the main box that would be my robot arm basement. I decided on the following dimensions:
- The walls would be 6mm thick
- The basement itself would be 60mm tall
- The basement is going to be a 120mm by 120mm box (subject to change)
- Wings that jut out 27mm on either side, they will allow me to clamp down the robot arm easier

These dimensions are all rough estimates of what I think the end project is going to look like, however, I'm not setting any of this in stone as it will be the final size of my PCB that dictates what the dimensions of this basement should be. 

I also had to learn how to make screw holes, and where to place them. This is where I made the decision to make the main structure of my basement actually the lid, where the bottom will screw on and off. This will allow me to have much easier access to my electronics when it's time to physically build the arm. I intentionally did not add the standoffs required to mount my PCB, as (like I previously explained), I want to save the final measurements surrounding the PCB for when I have that step done.

The last thing I did was add two small holes. One of these holes will allow the DC Barrel Jack to pass through and power the arm, and the other will allow me to flash the robot arm when it is fully assembled for easy debugging. \
<img height="250" alt="BasementLid" src="https://github.com/user-attachments/assets/338d5597-4c36-460d-8ac5-70746fafa1b9" />
<img height="250" alt="BasementBase" src="https://github.com/user-attachments/assets/4fc317d9-4746-499c-ba62-90295223901a" />

Time spent: ~2h

# 23/12/2026, 00:27: The Arm

To say that this is the session I encountered the bottleneck that would be my lack of design skills. The goal of this session was initially to design all three of the arm segments, and then put it all together in CAD as one big arm and I would be able to move on from CAD. I severely underestimated the difficulty and lack of prior planning I had going into this.

As you may notice from my initial design, I thought I would be making a long bar that would just attach to the base, and then it would have a capsule that stores each servo. So the first task was to complete that upper lid that would allow me to throw the base servo onto the top of the basement, while also allowing the wires to travel into the basement. 
\
\
<img height="250" alt="ArmAssembly2" src="https://github.com/user-attachments/assets/116121c2-f336-4243-ba2c-9efd6c4cf420" />
<img height="250" alt="ArmAssembly" src="https://github.com/user-attachments/assets/ecfcf469-b3f9-42ed-b572-d8615a40458b" />
\
After going back and forth on the design and how I would actually attach the servo to the base, I realized that the entire purpose of those servo ears are to be able to screw the servo into a surface. So I made a new design that put the servo into the "floor" of the ceiling rather than having it rest on top. I was then able to throw two cuts onto either side of the servo, and this is where I will be running all of the wires from the servos along the actual arm. 

Then, to clean up the look a bit, I added a lid to this basement that would screw on, just to keep the servo tucked away. I did unintentionally omit (I forgot) the cutouts that would be needed to run the wires like I did below, but I will fix that in the next session.

Now when it comes to making these actual arms, I didn't think it would be a big deal, as mentioned earlier. I threw together a big box and stuck a servo inside an even bigger capsule and almost called it a day. However, I realized that that the amount of weight I can probably put on the small brass gear of the base servo should probably be as minimal as possible. So, I redid my entire design and went a bit off the script of the initial plan to try and cut back on as much filament as possible that would need to be used, while hopefully not compromising on strength. The end result was the arm component that you see below.
\
\
<img height="200" alt="Lower Arm2" src="https://github.com/user-attachments/assets/ab874acd-7066-4e37-9f31-6b2c17ff4dac" />
<img height="200" alt="Lower Arm" src="https://github.com/user-attachments/assets/70eaf06a-0b4d-43dc-901c-142bdfac8e67" />
\
It is designed so that I should be able to squeeze the servo into it's socket, and then screw it in via the ears where it is almost entirely exposed with no capsule. This should save on a lot of weight. The inside of the arm is hollow to allow me to run the servo cable down, and then it has a cutout on the end so that I can route it out of the arm and into the basement, as it can't go through the bottom for obvious reasons. I have yet to design the holes for the servo horn to attach to the base of this component, however the reason for this is that I am taking some time to consider whether or not I should decrease the length of this arm component and then increase the lengths of the other arm components, which might allow the arm to become more functional (and will decrease the sideways torque on the base servo). 

This took a lot of time for not a lot of actual progress made, which is unfortunate. However, I do believe that with this design now cemented, I will be able to create the Upper Arm and Forearm pretty quickly, and might hopefully get to the actual hand as well in the next session. 

Goals for Next Session:
- Add the screw holes into the base of the Lower Arm so that it can attach to the Base Servo
- Complete the CAD for Upper Arm and Forearm
- Resize the Lower Arm based on final decision
- (At least) start designing the hand

While I know that this CAD is going to take me a long time, I am still confident in my progress, as I have more experience in designing PCBs versus CAD. 

Time Spent: ~3.5h





