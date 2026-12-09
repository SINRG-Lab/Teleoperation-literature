# <h1 align="center">Teleoperation Exploration</h1>


### Network Conditions
---
- [MATER: Mutually Aware Framework for Teleoperated-robot with Extended Reality [SIGMETRICS'26]](https://dl.acm.org/doi/pdf/10.1145/3805643)
- [Discrete Mode Decomposition Meets Shapley Value: Robust Signal Prediction in Tactile Internet [INFOCOM'26]](https://arxiv.org/pdf/2601.05323)
- [Measurement and Potential Field-Based Patient Modelling for Model-Mediated Tele-ultrasound [ICRA'26]](https://arxiv.org/pdf/2509.15325)


### Shared Autonomy: Balancing Human Control and Robot Intelligence
---
- [A Safety-Aware Shared Autonomy Framework with BarrierIK Using Control Barrier Functions [ICRA'26]](https://arxiv.org/pdf/2603.01705)
    - [Their Lab](https://www.ias.informatik.tu-darmstadt.de/Research/Overview)

- [Semi-Autonomous Teleoperation Using Differential Flatness of a Crane Robot for Aircraft In-Wing Inspection [ICRA'26]](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10857449)
    - [Their Lab](https://www.barc.uw.edu/)

- [A Shared Control Architecture for Vitreoretinal Surgery With Safety Guarantee Using Control Barrier Functions [ICRA'26]](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11358711)
    - [Their Lab](https://metropolis.scienze.univr.it/research-fields/)

- [Switchable Neural Teleoperation [ICRA'26]](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11696720)
- [A Model Predictive Control Approach to Blending in Shared Control [ICRA'26]](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11695704)


### Human-Robot Motion Retargeting
---
- *[DexTele: A Dual-Arm Dexterous Teleoperation System Based on Motion Retargeting and Adaptive Force Control [ICRA'26]](https://arxiv.org/pdf/2607.05883)
- *[Human Motion Intent Inferencing in Teleoperation Through a SINDy Paradigm [ICRA'26]](https://arxiv.org/pdf/2511.08377)
    - [Their Lab](https://xzhanglab.mines.edu/people/)



### Collision-Free
---
- [Real-Time and Accurate Collision-Free Teleoperation via Differentiable Constraint-Based Trajectory Planning [ICRA'26]](https://arxiv.org/pdf/2606.08725)



### Compliance Control
---
- [RoboMT: Human-Like Compliance Control for Assembly Via a Bilateral Robotic Teleoperation and Hybrid Mamba-Transformer Framework [ICRA'26]](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11037245)



### Smartphone-Based Teleoperation
---
- [Exploring Haptic Augmentation and Language Design for Smartphone-Based Teleoperation](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11696374)



### Hardware-Agnostic Teleoperation Frameworks
---
- [PAPRLE (Plug-And-Play Robotic Limb Environment): A Modular Ecosystem for Robotic Limbs [ICRA'26]](https://arxiv.org/pdf/2507.05555)
- [UTTG: A Universal Teleoperation Framework via Online Trajectory Generation [ICRA'26]](https://arxiv.org/pdf/2504.19736)



### Telehealth
---
- [An Anatomy-Aware Shared Control Approach for Assisted  Teleoperation of Lung Ultrasound Examinations [ICRA'26]](https://arxiv.org/pdf/2409.17395)
- [A Teleoperated Control for Robot-Aided Percutaneous Surgery: An Application to Needle Insertion in Nephrolithotomy [ICRA'26]](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11181145)



### Haptic feedback on stiffness
---
- *[Haptic Stiffness Perception Using Hand Exoskeletons in Tactile Robotic Telemanipulation [ICRA'26]](https://arxiv.org/pdf/2412.02613)
- [APEX-Glove: An Actuated, Open-Source, Hand-Exoskeleton Glove for Finger Motion Tracking and Kinesthetic 3D Force Feedback [ICRA'26]](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11697264)



### Dexterous Hands 
---
- [Learning to Design Soft Hands using Reward Models [ICRA'26]](https://arxiv.org/pdf/2510.17086)



### ACM SIGMETRICS 
---
- [SIGMETRICS 2027](https://www.sigmetrics.org/sigmetrics2027/)
    - deadline: January 4, 2027 23:59 AoE (abstract registration)

- [SIGMETRICS 2026 accepted teleop papers](https://www.sigmetrics.org/sigmetrics2026/accepted.html)
    - [MATER: Mutually Aware Framework for Teleoperated-robot with Extended Reality](https://dl.acm.org/doi/pdf/10.1145/3805643)
        - Limitation: 
            - Both sides wait for network updates to maintain states consistency
                - Robot cannot move without receiving user poses
                - XR cannot update without the robot’s feedback
                - Every user action requires a complete round-trip communication
            - Network delay, bandwidth fluctuation, missing and out-of-order packages slow or fail tasks
                - Robot can’t keep up with user motion speed and complexity
        - Solution:
            - Dynamically adjusts the input sizes & contents based on observed latency; 
            - Reconstruct delayed or missing information using sensing and prior information
            - Interpolate user motion gap on robot side; 
            - correct robot states, adjust robot commands based on user motion



### IEEE INFOCOM
---
- [INFOCOM 2027](https://infocom2027.ieee-infocom.org/)
    - deadline: 24 Jul 2026

- [INFOCOM 2026 accepted teleop papers](https://infocom2026.ieee-infocom.org/accepted-paper-list-main-conference)
    - [Discrete Mode Decomposition Meets Shapley Value: Robust Signal Prediction in Tactile Internet](https://arxiv.org/pdf/2601.05323)
        - Limitation:
            - When consistent real-time human control is temporarily not available, it is necessary to incorporate semiautonomous systems that can learn and predict the actions of both users and robots within short time windows.
            - Existing edge intelligence solution rely on historical signals which faces challenges when the underlying signal distribution changes rapidly.
        - Solution:
            - Discrete Mode Decomposition (DMD) to decompose discrete signals in TI into fundamental components which enables to isolate and extract meaningful patterns or “modes” from a complex signal.
            - Shapley Mode Value (SMV) quantitatively assesses the contribution of each mode to the overall prediction task which identifies the most informative components of the signal.



### IEEE RAS (Robotics & Automation Society)
---
- [ICRA 2027](https://2027.ieee-icra.org/)
    - deadline: January 8, 2027, at 23:59 PST

- [IROS 2027](https://2027.ieee-iros.org/)
    - deadline: March 1, 2027

- [CASE 2027](https://2027.ieeecase.org/)
    - deadline: March 1, 2027 (full paper)


- [ICRA 2026 accepted teleop papers](https://ras.papercept.net/conferences/conferences/ICRA26/program/ICRA26_KeywordIndexWeb.html#T)
    - [Measurement and Potential Field-Based Patient Modelling for Model-Mediated Tele-ultrasound](https://arxiv.org/pdf/2509.15325)
        - Limitation:
            - Large time delay make direct haptic force feedback impractical
            - Current Model-Mediated Teleop (MMT) did not capture spatial variations of the physical properties.
        - Solution:
            - MMT for abdominal ultrasound that incorporates measured position, forces, and torques to estimate different body stiffness.

    - [A Safety-Aware Shared Autonomy Framework with BarrierIK Using Control Barrier Functions [ICRA'26]](https://arxiv.org/pdf/2603.01705)
        - Problem:
            - Existing approaches treat safety as a soft constraint, which allows violations when task objectives dominate.
            - modeling safety as an extra cost term can lead to conflicting behaviors and carries the risk of lowering user satisfaction.
            - After blending safe operator command, and safe autonomous command, the new command could be unsafe.
        - Gap:
            - Control Barrier functions treat safety as a hard constraint, and well-established in autonomous robot control, but their application in shared control and shared autonomy remains limited.
            - AIM: Strictly enforce feasibility and collision-free motion in high DOF manipulation tasks.
        - Limitation:
            - Treating safety as a hard constraint can induce detours: safety-smoothness trade-off
            - Their implementation is discrete (they check commands every 10ms); they do not incorporate object velocity which means their safety policy is conservative when obstables move.
            - Their CBF design choise is fixed, not adapted to per-user or per-scene. (eg, gradually slow down or get closer to the object but more aggressive break)
            - Their CBF is step-wise approximation of the desired velocity based on robot velocity/torque and operator's position command. It means the controller only consider the immediate movement toward the target, rather than the entire future trajectory.


    - [Semi-Autonomous Teleoperation Using Differential Flatness of a Crane Robot for Aircraft In-Wing Inspection [ICRA'26]](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10857449)
        - Challenges:
            - Visual inspection of confined spaces such as aircraft wings is ergonomically challenging
            - Human experts can be slow when inspect the space and try to avoid obstacles.
        - Problem:
            - Motion induced oscillations of the camera (unwanted cam swing) causing collision
        - Gap:
            - Novel crane robot for aircraft wing inspection.


    - [DexTele: A Dual-Arm Dexterous Teleoperation System Based on Motion Retargeting and Adaptive Force Control](https://arxiv.org/pdf/2607.05883)
        - Problem:
            - Generalization: existing retargeting methods typically rely on paired human–robot datasets to train supervised mapping models, adding a new robot platform requires the collection of additional paired data.
            - Retargeting methods struggle to generalize across robot platforms
            - Current hand teleoperation fail to provide adaptive grasping for diverse objects.
        - Solution:
            - A unified teleoperation system that enables efficient cross-platform retargeting while supporting adaptive grasping for dexterous manipulation.
        - Gap: 
            - Realtime performance is constrained by the pose estimation algorithm.
            - Limited to upper body


    - [PAPRLE (Plug-And-Play Robotic Limb Environment):A Modular Ecosystem for Robotic Limbs](https://arxiv.org/pdf/2507.05555)
        - Limitation: 
            -  An arm suited for tabletop tasks is limited for reaching dishes in the sink and place it in the dishwasher.
        - Solution: 
            - Modularly pair operator and robot types at the same workstation

    - [Switchable Neural Teleoperation](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11696720)
        - Limitation:
            - Morphology gaps; control latency; limited perceptual feedback
        - Solution:
            - Shared autonomy between pure teleoperation and fully autonomous control:
                - Operator navigates coarse, long-horizon portions of a task,
                - Hands control to execute precise finger motions.
            
    - [An Anatomy-Aware Shared Control Approach for Assisted Teleoperation of Lung Ultrasound Examinations](https://arxiv.org/pdf/2409.17395)
        - Limitation: 
            - Lung Ultrasound (LUS): standard RGB + Haptic is not enough.
            - RGB: external cam can be occluded by the robot; ego cam is too close to the patient.
            - haptic: in practice, still hard to distinguish bone / soft tissue.
        - Solution: 
            - a 3D model of anatomical human body to guide the operator to place the probe.

    - [A Model Predictive Control Approach to Blending in Shared Control](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11695704)
        - Limitation:
            - abrupt shitfs in control authority that introduce dynamic transients
            - discontinuities in the assistance command affecting the robot motion
            - inability to guarantee compliance with system constrains post blending
            - direct transmission of stochasitc, high-frequency signals from the human input motion
            - Conventional blending techniques do NOT guarantee motion feasibility nor decision optimality.
        - Solution:
            - Shared Control: blending algorithms that combine human control inputs and (pre)planned trajectories.
            - Propose a constrained optimal control method.
    
    - [UTTG: A Universal Teleoperation Framework via Online Trajectory Generation](https://arxiv.org/pdf/2504.19736)
        - Limitation: 
            - Hardware-specific accessory kits require complicated fabrication 
            - Learning-based methods map human input trajectories to robot motion commands require platform-specific simulation, training, and parameter tuning.
            - Control frequency mismatch between human input devices (10–50 Hz) and robot controllers (200–1000 Hz)
        - Solution:
            - Standardized I/O interfaces with automatic URDF  configuration tool enable plug-and-play teleoperation across robotic platforms.
            - Online trajectory generation using cubic spline interpolation.
    


    - [Haptic Stiffness Perception Using Hand Exoskeletons in Tactile Robotic Telemanipulation [ICRA'26]](https://arxiv.org/pdf/2412.02613)
        - **Mind-Blowing: Telemanipulation; perceiving the physical properties (determine if a tissue contains a tumor or strawberry is ripe)**
        - Limitation:
            - haptic feedback is used for object recognition, charactertistics assessment
            - But on studies have explored human wearing hand exoskeletons to perceive the stiffness of remote objects relying solely on remote tactile sensing and kinesthetic haptic feedback.
        - Solution:
            - Bilateral telemanipulation setup with kinesthetic haptic feedback using exoskeletal glove.

    - [Learning to Design Soft Hands using Reward Models](https://arxiv.org/pdf/2510.17086)
        - Limitation: 
            - Current Robotic design and control requires extensive domain expertise.
            - Engineers often rely on intuition or costly trai-and-error iterations.
        - Solution:
            - A framework for learning to design soft robotic hands using a reward model.
    


    - [Human Motion Intent Inferencing in Teleoperation Through a SINDy Paradigm [ICRA'26]](https://arxiv.org/pdf/2511.08377)
        - Challenges:
            - operator's inconsistent motions
            - lingering in a single pose
            - erratic suboptimal behaviors
            - transitions between goals
        - Limitation:
            - For discrete goal locations, probabilistic methods shortcut the inference via an inverse distance method to the nearest goals to disambiguate an operator intended goal state.
            - existing methods do not account for discontinuous motion including sudden starts or hesitations.
            - current intent inference methods often ignore subtle motion that can be strong indicators for a sudden change in intent
            - determining the emergence of a new goal state is still an open problem within the intent inferencing field.


    - [A Teleoperated Control for Robot-Aided Percutaneous Surgery: An Application to Needle Insertion in Nephrolithotomy](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11181145)
        - Limitation:
        - Solution:


    - [A Shared Control Architecture for Vitreoretinal Surgery With Safety Guarantee Using Control Barrier Functions [ICRA'26]](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11358711)
        - Limitation:
        - Solution:

    - [APEX-Glove: An Actuated, Open-Source, Hand-Exoskeleton Glove for Finger Motion Tracking and Kinesthetic 3D Force Feedback](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11697264)
        - Limitation:
        - Solution:

    - [Real-Time and Accurate Collision-Free Teleoperation via Differentiable Constraint-Based Trajectory Planning [ICRA'26]](https://arxiv.org/pdf/2606.08725)
        - Limitation:
        - Solution:



- [IROS 2026 accepted teleop papers](https://2026.ieee-iros.org/program/paper-index/?q=teleoperation)
    - paper1
    - paper2

- [CASE 2026 accepted teleop papers](https://ras.papercept.net/conferences/scripts/rtf/CASE26_KeywordIndexWeb.html#T)
    - paper1
    - paper2

