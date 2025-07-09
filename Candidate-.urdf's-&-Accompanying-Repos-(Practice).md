- Linorobot: This appears to be one of the most common choices for learning. It's just a simple, no frills plain powerbase that functionality and appendages can be easily added to. As such, Linorobot is often described in the robotics community as being a "Swiss Army Knife". (Note: Only the newer Linorobot2 is ROS2 compatible. The original Linorobot that you might've seen is ROS1 based.)

> - Website: https://linorobot.org/
> - Documentation & Tutorials: https://github.com/linorobot/linorobot/wiki
> - Main Repo (Contains .urdf's): https://github.com/linorobot/linorobot2
> - Optional Microcontroller & Kinematics Firmware Companion: https://github.com/linorobot/linorobot2_hardware
> - Variations Available: Linorobot2 2WD, Linorobot2 4WD, Linorobot Mecanum



- ROMR: "ROMR" stands for “ROS-based Open-source Mobile Robot" and it was designed primarily as an autonomous commercial transport robot for heavy loads. This one was found by Bob and seems to be a close match for what we eventually want the base of our robot to be like and, just like some of the other options on the list, it includes LIDAR. The hardware would likely be quite cheap to purchase but currently a fully built version doesn't appear to be available and although many of the parts are available off the shelf, some of them would need to be manufactured by us out of aluminum which might push the cost figure quite a bit north of the $1,500 USD figure quoted in the paper ($1,500 USD seems to be an estimated cost for the robot assuming no tooling/manufacturing costs for the metal components and assumes 2021-2022 component/materials pricing). The internals of the robot (the Arduino, Jetson, and ODrive) will also need to be set up and debugged. There is a github repo (no .urdf is available by default but one could be assembled from the Xacros in the repo for the various components) and an Arxiv paper available but the repo does not appear to have been substantially updated since the time the paper was published in 2023 and everything was written for older versions of ROS/Gazebo. Since this was a one-off research project, there is also almost no documentation to speak of outside of the paper and there is no community or company to reach out to for support. However, given the fabrication requirements, the fact that the software was designed to work with older versions of ROS 2 and Gazebo, and the lack of any additional documentation or support beyond the paper probably makes this a significantly more challenging and advanced option.

> - Main Repo (Contains Xacros): https://github.com/LinusNEP/ROS-Mobile-Robot
> - Main Paper: https://arxiv.org/abs/2210.01627



- Husarion: This is family of robots that Bob found and it looks great too! The documentation is thorough and high quality. It even has preassembled bots that appear to be available for purchase off the website.

> - Website: https://husarion.com/#robots
> - Documentation & Tutorials: https://husarion.com/manuals/ ; 
> - Main Repo: https://github.com/husarion/rosbot_ros
> - Panther/Lynx Repo: https://github.com/husarion/husarion_ugv_ros/
> - Variations Available: ROSbot 3, ROSbot 3 Pro, ROSbot 3 XL, Husarion Panther, Husarion Lynx



- Turtlebot 4: This is another great first learning project. It's very simple, is roomba-esque, and there is even a cheap hardware kit available for purchase off the shelf.

> - Website: https://www.turtlebot.com/
> - Hardware For Purchase: https://clearpathrobotics.com/turtlebot-4/
> - Documentation & Tutorials: https://turtlebot.github.io/turtlebot4-user-manual/
> - Main Repo (Contains URDF): https://github.com/turtlebot/turtlebot4_simulator



- MobileALOHA: This is by far, the most advanced and complex candidate. It comes from a team at Stanford and is meant to be trained using a combination of simulation and teleoperation. It's a bit more complex and has two multiaxis extensible robotic arms with grippers for completing tasks as well as several cameras and other sensors and can easily be set up to work with Apple Vision Pro for teleoperation. It is capable of learning to complete fairly complex household tasks though such as cooking an egg, recognizing/retrieving/folding laundry, cleaning tabletops, loading a dishwasher, etc... It's probably a bit beyond a first time beginner project but it might be a good second project to learn from, especially since there are community versions of it available that work with both Gazebo/ROS2 and with NVIDIA's Isaac. The documentation is much more extensive as well and whereas most of the other candidates on the list use older and simpler solutions targeted more at the DIY and educational sectors, ALOHA would provide an excellent and user friendly introduction to where AI robotics is at  currently and especially some of the more modern and advanced tools and packages for training and ML engineering. ALOHA is currently one of the most common starting points for many people/teams looking to get into embodied AI and humanoid robots. It even has a full Bill of Materials and detailed assembly instructions available for teams looking to get acquainted with the actual nuts and bolts of building, maintaining, and servicing robots.

> - Website: https://mobile-aloha.github.io/
> - Paper: http://arxiv.org/abs/2401.02117
> - Documentation & Tutorial's: https://docs.google.com/document/d/1_3yhWjodSNNYlpxkRCPIlvIAaQ76Nqk2wsqhnEVM6Dc/edit?tab=t.0
> - Main Repos (No URDF): https://github.com/MarkFzp/mobile-aloha ; https://github.com/MarkFzp/act-plus-plus
> - AgileX Community Repo (Contains URDF); https://github.com/agilexrobotics/mobile_aloha_sim
> - Datasets: https://drive.google.com/drive/folders/1FP5eakcxQrsHyiWBRDsMRvUfSxeykiDc



