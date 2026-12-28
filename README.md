# Humanoid-Robots-Experiment-4
Simulation of simple humanoid robot moements such as walking, turning and arm movement, using MuJoCo

## Project Overview
This project focuses on the design, modelling and simulation of a humanoid robot using the MuJoCo physics engine.
The humanoid robot will be developed from scratch, with custom-defined links, joints, physical properties and control algorithms.
The simulation aims to demonstrate fundamental humanoid movements, including walking, turning and coordinated arm movements.

## Objectives
- Design and develop a humanoid robot model from scratch.
- Define the robot's kinematic and dynamic properties.
- Implement and test individual joint movements.
- Develop basic standing and balancing capabilities.
- Implement forward and backward walking.
- Implement turning movements.
- Develop coordinated upper-body and lower-body movements.

## Robot Specifications
The robot will initially consist of the following components:

| Component     | Configuration                  |

| Head and Neck | Neck joints                    |
| Shoulders     | Left and right shoulder joints |
| Elbows        | Left and right elbow joints    |
| Wrists        | Left and right wrist joints    |
| Hips          | Left and right hip joints      |
| Knees         | Left and right knee joints     |
| Ankles        | Left and right ankle joints    |
| Hands         | Rigid bodies, no finger joints |
| Feet          | Rigid bodies, no toe joints    |

*Exact joint degrees of freedom, dimensions, mass distribution and actuator specifications will be defined during the design phase.*

## Technologies Used
- **MuJoCo 3.11.0** – Physics simulation engine
- **Python 3.10** – Simulation scripting and control implementation
- **MJCF** – Robot model description
- **Git** – Version control
- **GitHub** – Collaborative development

## Project Structure
```text
Humanoid-Robots-Experiment-4/
│
├── README.md
├── .gitignore
│
├── models/
├── simulation/
├── controllers/
├── scripts/
├── tests/
└── docs/
```

## Planned Simulation Tasks
1. Humanoid model creation.
2. Individual joint movement testing.
3. Standing and stability testing.
4. Walking implementation.
5. Turning and directional movement.
6. Coordinated arm movements.
7. Integration of upper-body and lower-body control.

## Development Roadmap
- [ ] Environment setup
- [ ] Humanoid architecture design
- [ ] MJCF model development
- [ ] Joint configuration and testing
- [ ] Basic joint controllers
- [ ] Standing and balancing
- [ ] Walking
- [ ] Turning
- [ ] Arm movement
- [ ] Complete simulation integration

## Contributors
- Chaitanya
- Anushka

## Repository Status
Currently in the initial development and architecture design phase.
