# <h1 align="center">Teleoperation Exploration</h1>


### Shared Autonomy: Balancing Human Control and Robot Intelligence
---
- <a href="https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11696720" target="_blank" rel="noopener noreferrer">Switchable Neural Teleoperation [ICRA'26]</a>
- <a href="https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11695704" target="_blank" rel="noopener noreferrer">A Model Predictive Control Approach to Blending in Shared Control [ICRA'26]</a>
- <a href="https://arxiv.org/pdf/2603.01705" target="_blank" rel="noopener noreferrer">A Safety-Aware Shared Autonomy Framework with BarrierIK Using Control Barrier Functions [ICRA'26]</a>
    - <a href="https://www.ias.informatik.tu-darmstadt.de/Research/Overview" target="_blank" rel="noopener noreferrer">Their Lab</a>

- <a href="https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11358711" target="_blank" rel="noopener noreferrer">A Shared Control Architecture for Vitreoretinal Surgery With Safety Guarantee Using Control Barrier Functions [ICRA'26]</a>
    - <a href="https://metropolis.scienze.univr.it/research-fields/" target="_blank" rel="noopener noreferrer">Their Lab</a>

- <a href="https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10857449" target="_blank" rel="noopener noreferrer">Semi-Autonomous Teleoperation Using Differential Flatness of a Crane Robot for Aircraft In-Wing Inspection [ICRA'26]</a>
    - <a href="https://www.barc.uw.edu/" target="_blank" rel="noopener noreferrer">Their Lab</a>



### Human-Robot Motion Retargeting
---
- *<a href="https://arxiv.org/pdf/2607.05883" target="_blank" rel="noopener noreferrer">DexTele: A Dual-Arm Dexterous Teleoperation System Based on Motion Retargeting and Adaptive Force Control [ICRA'26]</a>
- *<a href="https://arxiv.org/pdf/2511.08377" target="_blank" rel="noopener noreferrer">Human Motion Intent Inferencing in Teleoperation Through a SINDy Paradigm [ICRA'26]</a>
    - <a href="https://xzhanglab.mines.edu/people/" target="_blank" rel="noopener noreferrer">Their Lab</a>



### Network Conditions
---
- <a href="https://dl.acm.org/doi/pdf/10.1145/3805643" target="_blank" rel="noopener noreferrer">MATER: Mutually Aware Framework for Teleoperated-robot with Extended Reality [SIGMETRICS'26]</a>
- <a href="https://arxiv.org/pdf/2601.05323" target="_blank" rel="noopener noreferrer">Discrete Mode Decomposition Meets Shapley Value: Robust Signal Prediction in Tactile Internet [INFOCOM'26]</a>



### Hardware-Agnostic Teleoperation Frameworks
---
- <a href="https://arxiv.org/pdf/2507.05555" target="_blank" rel="noopener noreferrer">PAPRLE (Plug-And-Play Robotic Limb Environment): A Modular Ecosystem for Robotic Limbs [ICRA'26]</a>
- <a href="https://arxiv.org/pdf/2504.19736" target="_blank" rel="noopener noreferrer">UTTG: A Universal Teleoperation Framework via Online Trajectory Generation [ICRA'26]</a>



### Telehealth
---
- <a href="https://arxiv.org/pdf/2409.17395" target="_blank" rel="noopener noreferrer">An Anatomy-Aware Shared Control Approach for Assisted  Teleoperation of Lung Ultrasound Examinations [ICRA'26]</a>
- <a href="https://arxiv.org/pdf/2509.15325" target="_blank" rel="noopener noreferrer">Measurement and Potential Field-Based Patient Modelling for Model-Mediated Tele-ultrasound [ICRA'26]</a>
- <a href="https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11181145" target="_blank" rel="noopener noreferrer">A Teleoperated Control for Robot-Aided Percutaneous Surgery: An Application to Needle Insertion in Nephrolithotomy [ICRA'26]</a>



### Haptic feedback on stiffness
---
- *<a href="https://arxiv.org/pdf/2412.02613" target="_blank" rel="noopener noreferrer">Haptic Stiffness Perception Using Hand Exoskeletons in Tactile Robotic Telemanipulation [ICRA'26]</a>



### Dexterous Hands 
---
- <a href="https://arxiv.org/pdf/2510.17086" target="_blank" rel="noopener noreferrer">Learning to Design Soft Hands using Reward Models [ICRA'26]</a>


### Ergonomics
---
- []()




### IEEE RAS (Robotics & Automation Society)
---
- <a href="https://2027.ieee-icra.org/" target="_blank" rel="noopener noreferrer">ICRA 2027</a>
    - deadline: January 8, 2027, at 23:59 PST

- <a href="https://2027.ieee-iros.org/" target="_blank" rel="noopener noreferrer">IROS 2027</a>
    - deadline: March 1, 2027

- <a href="https://2027.ieeecase.org/" target="_blank" rel="noopener noreferrer">CASE 2027</a>
    - deadline: March 1, 2027 (full paper)

- <a href="https://ras.papercept.net/conferences/conferences/ICRA26/program/ICRA26_KeywordIndexWeb.html#T" target="_blank" rel="noopener noreferrer">ICRA 2026 accepted teleop papers</a>
    - <a href="https://arxiv.org/pdf/2507.05555" target="_blank" rel="noopener noreferrer">PAPRLE (Plug-And-Play Robotic Limb Environment):A Modular Ecosystem for Robotic Limbs</a>
        - Limitation: 
            -  An arm suited for tabletop tasks is limited for reaching dishes in the sink and place it in the dishwasher.
        - Solution: 
            - Modularly pair operator and robot types at the same workstation

    - <a href="https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11696720" target="_blank" rel="noopener noreferrer">Switchable Neural Teleoperation</a>
        - Limitation:
            - Morphology gaps; control latency; limited perceptual feedback
        - Solution:
            - Shared autonomy between pure teleoperation and fully autonomous control:
                - Operator navigates coarse, long-horizon portions of a task,
                - Hands control to execute precise finger motions.
            
    - <a href="https://arxiv.org/pdf/2409.17395" target="_blank" rel="noopener noreferrer">An Anatomy-Aware Shared Control Approach for Assisted Teleoperation of Lung Ultrasound Examinations</a>
        - Limitation: 
            - Lung Ultrasound (LUS): standard RGB + Haptic is not enough.
            - RGB: external cam can be occluded by the robot; ego cam is too close to the patient.
            - haptic: in practice, still hard to distinguish bone / soft tissue.
        - Solution: 
            - a 3D model of anatomical human body to guide the operator to place the probe.

    - <a href="https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11695704" target="_blank" rel="noopener noreferrer">A Model Predictive Control Approach to Blending in Shared Control</a>
        - Limitation:
            - abrupt shitfs in control authority that introduce dynamic transients
            - discontinuities in the assistance command affecting the robot motion
            - inability to guarantee compliance with system constrains post blending
            - direct transmission of stochasitc, high-frequency signals from the human input motion
            - Conventional blending techniques do NOT guarantee motion feasibility nor decision optimality.
        - Solution:
            - Shared Control: blending algorithms that combine human control inputs and (pre)planned trajectories.
            - Propose a constrained optimal control method.
    
    - <a href="https://arxiv.org/pdf/2504.19736" target="_blank" rel="noopener noreferrer">UTTG: A Universal Teleoperation Framework via Online Trajectory Generation</a>
        - Limitation: 
            - Hardware-specific accessory kits require complicated fabrication 
            - Learning-based methods map human input trajectories to robot motion commands require platform-specific simulation, training, and parameter tuning.
            - Control frequency mismatch between human input devices (10–50 Hz) and robot controllers (200–1000 Hz)
        - Solution:
            - Standardized I/O interfaces with automatic URDF  configuration tool enable plug-and-play teleoperation across robotic platforms.
            - Online trajectory generation using cubic spline interpolation.
    
    - <a href="https://arxiv.org/pdf/2509.15325" target="_blank" rel="noopener noreferrer">Measurement and Potential Field-Based Patient Modelling for Model-Mediated Tele-ultrasound</a>
        - Limitation:
            - Large time delay make direct haptic force feedback impractical
            - Current Model-Mediated Teleop (MMT) did not capture spatial variations of the physical properties.
        - Solution:
            - MMT for abdominal ultrasound that incorporates measured position, forces, and torques to estimate different body stiffness.

    - <a href="https://arxiv.org/pdf/2412.02613" target="_blank" rel="noopener noreferrer">Haptic Stiffness Perception Using Hand Exoskeletons in Tactile Robotic Telemanipulation [ICRA'26]</a>
        - **Mind-Blowing: Telemanipulation; perceiving the physical properties (determine if a tissue contains a tumor or strawberry is ripe)**
        - Limitation:
            - haptic feedback is used for object recognition, charactertistics assessment
            - But on studies have explored human wearing hand exoskeletons to perceive the stiffness of remote objects relying solely on remote tactile sensing and kinesthetic haptic feedback.
        - Solution:
            - Bilateral telemanipulation setup with kinesthetic haptic feedback using exoskeletal glove.

    - <a href="https://arxiv.org/pdf/2510.17086" target="_blank" rel="noopener noreferrer">Learning to Design Soft Hands using Reward Models</a>
        - Limitation: 
            - Current Robotic design and control requires extensive domain expertise.
            - Engineers often rely on intuition or costly trai-and-error iterations.
        - Solution:
            - A framework for learning to design soft robotic hands using a reward model.
    
    - <a href="https://arxiv.org/pdf/2607.05883" target="_blank" rel="noopener noreferrer">DexTele: A Dual-Arm Dexterous Teleoperation System Based on Motion Retargeting and Adaptive Force Control</a>
        - Limitation:
            - Generalization: existing retargeting methods typically rely on paired human–robot datasets to train supervised mapping models, adding a new robot platform requires the collection of additional paired data.
            - Current hand teleoperation fail to provide adaptive grasping for diverse objects.
        - Solution:
            - A unified teleoperation system that enables efficient cross-platform retargeting while supporting adaptive grasping for dexterous manipulation.

    - <a href="https://arxiv.org/pdf/2511.08377" target="_blank" rel="noopener noreferrer">Human Motion Intent Inferencing in Teleoperation Through a SINDy Paradigm [ICRA'26]</a>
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
    

    - <a href="https://arxiv.org/pdf/2603.01705" target="_blank" rel="noopener noreferrer">A Safety-Aware Shared Autonomy Framework with BarrierIK Using Control Barrier Functions [ICRA'26]</a>
        - Limitation:
            - Existing approaches treat safety as a soft constraint, which allows violations when task objectives dominate.
            - modeling safety as an extra cost term can lead to conflicting behaviors and carries the risk of lowering user satisfaction.
            - control barrier functions (CBFs) are designed to ensure forward invariance of safety sets (do not compromise between safety and task performance), but their application in shared control and shared autonomy remains limited.
            - AIM: Strictly enforce feasibility and collision-free motion in high DOF manipulation tasks.


    - <a href="https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10857449" target="_blank" rel="noopener noreferrer">Semi-Autonomous Teleoperation Using Differential Flatness of a Crane Robot for Aircraft In-Wing Inspection [ICRA'26]</a>
        - Challenges:
            - Visual inspection of confined spaces such as aircraft wings is ergonomically challenging
        - Limitation:
            - Human experts can be slow when inspect the space and try to avoid obstacles.
            - Motion induced oscillations of the camera.


    - <a href="https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11181145" target="_blank" rel="noopener noreferrer">A Teleoperated Control for Robot-Aided Percutaneous Surgery: An Application to Needle Insertion in Nephrolithotomy</a>
        - Limitation:
        - Solution:


    - <a href="https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11358711" target="_blank" rel="noopener noreferrer">A Shared Control Architecture for Vitreoretinal Surgery With Safety Guarantee Using Control Barrier Functions [ICRA'26]</a>
        - Limitation:
        - Solution:



- <a href="https://2026.ieee-iros.org/program/paper-index/?q=teleoperation" target="_blank" rel="noopener noreferrer">IROS 2026 accepted teleop papers</a>
    - paper1
    - paper2

- <a href="https://ras.papercept.net/conferences/scripts/rtf/CASE26_KeywordIndexWeb.html#T" target="_blank" rel="noopener noreferrer">CASE 2026 accepted teleop papers</a>
    - paper1
    - paper2



### ACM SIGMETRICS 
---
- <a href="https://www.sigmetrics.org/sigmetrics2027/" target="_blank" rel="noopener noreferrer">SIGMETRICS 2027</a>
    - deadline: January 4, 2027 23:59 AoE (abstract registration)

- <a href="https://www.sigmetrics.org/sigmetrics2026/accepted.html" target="_blank" rel="noopener noreferrer">SIGMETRICS 2026 accepted teleop papers</a>
    - <a href="https://dl.acm.org/doi/pdf/10.1145/3805643" target="_blank" rel="noopener noreferrer">MATER: Mutually Aware Framework for Teleoperated-robot with Extended Reality</a>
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
- <a href="https://infocom2027.ieee-infocom.org/" target="_blank" rel="noopener noreferrer">INFOCOM 2027</a>
    - deadline: 24 Jul 2026

- <a href="https://infocom2026.ieee-infocom.org/accepted-paper-list-main-conference" target="_blank" rel="noopener noreferrer">INFOCOM 2026 accepted teleop papers</a>
    - <a href="https://arxiv.org/pdf/2601.05323" target="_blank" rel="noopener noreferrer">Discrete Mode Decomposition Meets Shapley Value: Robust Signal Prediction in Tactile Internet</a>
        - Limitation:
            - When consistent real-time human control is temporarily not available, it is necessary to incorporate semiautonomous systems that can learn and predict the actions of both users and robots within short time windows.
            - Existing edge intelligence solution rely on historical signals which faces challenges when the underlying signal distribution changes rapidly.
        - Solution:
            - Discrete Mode Decomposition (DMD) to decompose discrete signals in TI into fundamental components which enables to isolate and extract meaningful patterns or “modes” from a complex signal.
            - Shapley Mode Value (SMV) quantitatively assesses the contribution of each mode to the overall prediction task which identifies the most informative components of the signal.