<div align="center">
  <img src="./assets/profile-lab.svg" width="100%" alt="Lorenzo Guiducci · Biomedical Robotics &amp; Embodied AI. An animated robot manipulator tracks a target." />
</div>

# Lorenzo Guiducci

**Biomedical robotics engineer working on embodied AI and assistive robotics.**

I build systems that turn natural-language requests and camera observations into robot actions. My work spans object grasping on TIAGo++, learning from demonstrations, and coordinating multiple robots through language-based planning.

[LinkedIn](https://linkedin.com/in/lorenzo-guiducci-147b0518b) · [Google Scholar](https://scholar.google.com/citations?user=_R6_cJ8AAAAJ) · [Email](mailto:guiduccilorenzo@gmail.com)

## Selected projects

| Project | What to explore |
| --- | --- |
| [**VLAs · TIAGo integration**](https://github.com/Morrias/VLAs) | A modular VLA inference pipeline on TIAGo Dual, with ROS and MoveIt integration. Start with the architecture diagram. |
| [**DRYADS · Mission Control Desk**](https://github.com/Morrias/DRYADS) | A multi-agent system that breaks natural-language requests into robot tasks, allocates them across a fleet, and gives operators a web interface to supervise execution. |
| [**RLDS Dataset Builder**](https://github.com/Morrias/rlds_dataset_builder) | A worked example for converting trajectory data into RLDS, with a starting point for adapting your own datasets. |

## From perception to action

<img src="./assets/perception-flow.svg" width="100%" alt="An animated signal travels from RGB-D perception and language to planning, then to robot execution." />

- **Perception:** use RGB-D and open-vocabulary detection to locate everyday objects and estimate grasp poses.
- **Manipulation:** compare geometric grasp planning with vision-language-action models, using demonstrations collected on the robot.
- **Orchestration:** translate a request into tasks and coordinate which robot performs each one.

**Tools:** Python · ROS · MoveIt · PyTorch · OpenCV

I’m interested in collaborations on assistive manipulation, robot learning, and multi-robot coordination.
