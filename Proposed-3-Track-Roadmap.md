### 3 Track Approach

***
Track #1: Building & Modifying a .urdf, Computer Vision & Validation, and Robotic Operation Stack (Frank & Jon, Linorobot)

> * **(1)** Learn to add a powerbase, mechanical joints, wheels, etc... to Linorobot's pre-existing .urdf

> * **(2)** Choose a suite of visual sensors (cameras, lidar, etc…) for an eventual prototype robot

> * **(3)** Design a reasonable plan for a full control stack (hardware boards, software, etc…) for both movement and sensors to control and accomplish the necessary tasks with a robot like the one we will eventually be building

> * **(4)** Speak to painting experts to research and identify the most common types of paint defects, mistakes, and pitfalls of the painting process which will eventually need to be visually identified by the system.  

> * **(5)** Create a detailed plan for the gathering and pre-processing of visual training data and validation

> * **(6)** Figure out what the all steps are going to need to be to start from a physical robot, capture physical data from it, use that data to build an accurate .urdf, and then practice that process by building a .urdf from scratch with some placeholder data
***
Track #2: Learning to Control a Robot in Simulation, Training & & Deploying a Robotic AI Model (Don & Matthew, Turtlebot)

> * **(1)** Learn how to set up and use ROS 2 Jazzy, Gazebo Harmonic, Gym-Gazebo2, and Gym-Ignition

> * **(2)** Learn how to set up and use ROS 2 Bridge (and/or ZeroMQ) to get ROS 2 and Gazebo to talk to each other in real time (mastering callbacks, cmd_vel, DDS events, services, params, timers, etc…)

> * **(3)** Use the pre-existing “off the shelf” Turtlebot .urdf to actually practice using ROS 2 to control a robot in Gazebo and how to send data, sensor messages, topics, actions, and commands back and forth between ROS 2 and Gazebo

> * **(4)** Research the details of each step in process of training an instance of GR00T N1.5 and the important decisions that will need to be made along the way (Systems 1 & 2)

> * **(5)** Choose some basic mechanical and vision related tasks for Turtlebot to be able to complete in virtual and practice appropriate task decomposition

> * **(6)** Practice actually training and troubleshooting an instance of GR00T N1.5 to control a simple robot (Turtlebot) in virtual and accomplish some basic computer vision tasks
***
Optional: After Tracks #1 & #2 are completed, order an actual physical Turtlebot, Don, Matthew, Frank & Jon together practice actually hooking up ROS 2 to it’s control systems, and try using our newly trained version of GR00T N1.5 to control a Turtlebot in the real world and then practice performing some basic RLHF fine tuning with the real world data collected
***
Track #3: Building an Early Prototype, Creating Renders to Solicit Funding (Bob & Engineer, OpenAMR + ROMR + Modifications)

> * **(1)** Actually commit a living master list of desired robotic capabilities and tasks to paper that the whole team can reference and categorize them as short term/high priority,  medium term/less urgent, long term/advanced

> * **(2)** Study the OpenAMR & ROMR papers, documentation, and repos and then commit a plan to paper with actual text and drawings for what the eventual first prototype (your modified hybrid version of OpenAMR+ROMR) should be and exactly what capabilities that first prototype specifically should have

> * **(3)** Come up with a tentative bill of materials and fabrication plan that includes all the parts for the prototype (keep track of cost for future reference)

> * **(4)** Fabricating, building, programming (with Frank & Jon’s help), testing, and troubleshooting a physical hybrid of OpenAMR + ROMR (sans AI) according to your plans

> * **(5)** Iteratively problem solving, modifying and improving the hardware to be a prototype version of the final product

>* **(6)** Learn Blender/Keyshot and use it to create renders to be used to solicit funding
***
Finally, we all come together at the end to create our own .urdf for the new prototype robot, practice teleoperating it in both virtual and the real world, and crafting and executing an iterative plan for visual data gathering and training an instance of GR00T N1.5 to control the new prototype
***
### **Overview of the Training Process:**
### **scope → data → pre‑train → fine‑tune → validate → deploy → keep‑learning**
***
