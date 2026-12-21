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
