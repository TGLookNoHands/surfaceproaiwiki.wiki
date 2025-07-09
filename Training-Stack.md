            ┌─────────────┐         ZeroMQ / ROS 2 Bridge            ┌───────────────┐
            │  ROS 2 stack│  <───DDS topics / services────────────►  │Gazebo Harmonic│
            │  (Humble/   │                                          │ + gym-gazebo2 │
            │   Jazzy)    │  ◄───sensor msgs / cmd_vel─────────────  │+ gym-ignition │
            └──────┬──────┘                                          └─────┬──────-──┘
                   │                                                    GR00T SDK
                   │  (tensor/JSON)                                 fine-tuning / RL
                   ▼
            ┌─────────────┐
            │ GR00T N1 FM │  <—国产/ROS-bag-to-groot—►  groot_lerobot dataset
            │  (NGC cmd)  │
            └─────────────┘
