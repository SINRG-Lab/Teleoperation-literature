# <h1 align="center">Teleoperation Exploration</h1>

### Modularly pair operator and robot types at the same workstation
---
- [PAPRLE (Plug-And-Play Robotic Limb Environment): A Modular Ecosystem for Robotic Limbs [ICRA'26]](https://arxiv.org/pdf/2507.05555)


### Shared Autonomy between operator and robot
---
- [Switchable Neural Teleoperation [ICRA'26]](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11696720)
- [A Model Predictive Control Approach to Blending in Shared Control [ICRA'26]](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11695704)


### Network condition induced synchronization mismatch
---
- [MATER: Mutually Aware Framework for Teleoperated-robot with Extended Reality [ICRA'26]](https://dl.acm.org/doi/pdf/10.1145/3805643)


### Telehealth
---
- [An Anatomy-Aware Shared Control Approach for Assisted  Teleoperation of Lung Ultrasound Examinations [ICRA'26]](https://arxiv.org/pdf/2409.17395)



### Haptic / Dexterous Hands
---




### IEEE RAS (Robotics & Automation Society)
---
- [ICRA 2027](https://2027.ieee-icra.org/)
    - deadline: January 8, 2027, at 23:59 PST

- [IROS 2027](https://2027.ieee-iros.org/)
    - deadline: March 1, 2027

- [CASE 2027](https://2027.ieeecase.org/)
    - deadline: March 1, 2027 (full paper)

- [ICRA 2026 accepted teleop papers](https://ras.papercept.net/conferences/conferences/ICRA26/program/ICRA26_KeywordIndexWeb.html#T)
    - [PAPRLE (Plug-And-Play Robotic Limb Environment):A Modular Ecosystem for Robotic Limbs](https://arxiv.org/pdf/2507.05555)
        - An arm suited for tabletop tasks is limited for reaching dishes in the sink and place it in the dishwasher.

    - [Switchable Neural Teleoperation](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11696720)
        - Shared autonomy between pure teleoperation and fully autonomous control:
            - Operator navigates coarse, long-horizon portions of a task,
            - Hands control to execute precise finger motions.
            
    - [An Anatomy-Aware Shared Control Approach for Assisted Teleoperation of Lung Ultrasound Examinations](https://arxiv.org/pdf/2409.17395)
        - Lung Ultrasound (LUS): standard RGB + Haptic is not enough.
            - RGB: external cam can be occluded by the robot; ego cam is too close to the patient.
            - haptic: in practice, still hard to distinguish bone / soft tissue.
        - Propose a 3D model of anatomical human body to guide the operator to place the probe.

    - [A Model Predictive Control Approach to Blending in Shared Control](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11695704)
        - Shared Control: blending algorithms that combine human control inputs and (pre)planned trajectories.
        - Conventional blending techniques do NOT guarantee motion feasibility nor decision optimality.
        - Propose a constrained optimal control method.


- [IROS 2026 accepted teleop papers](https://2026.ieee-iros.org/program/paper-index/?q=teleoperation)
    - paper1
    - paper2

- [CASE 2026 accepted teleop papers](https://ras.papercept.net/conferences/scripts/rtf/CASE26_KeywordIndexWeb.html#T)
    - paper1
    - paper2

### ACM SIGMETRICS 
---
- [SIGMETRICS 2027](https://www.sigmetrics.org/sigmetrics2027/)
    - deadline: January 4, 2027 23:59 AoE (abstract registration)

- [SIGMETRICS 2026 accepted teleop papers](https://www.sigmetrics.org/sigmetrics2026/accepted.html)
    - [MATER: Mutually Aware Framework for Teleoperated-robot with Extended Reality](https://dl.acm.org/doi/pdf/10.1145/3805643)
        - Both sides wait for network updates to maintain states consistency
            - Robot cannot move without receiving user poses
            - XR cannot update without the robot’s feedback
            - Every user action requires a complete round-trip communication
        - Network delay, bandwidth fluctuation, missing and out-of-order packages slow or fail tasks
            - Robot can’t keep up with user motion speed and complexity