WMX3 Robot Option
=================

Overview
--------

The WMX3 Robot Option moves an arm without MoveIt2 or any other planner. You
send a joint target or a tool pose to a ROS 2 service, and the WMX engine solves
the kinematics and runs the move. Only the WMX R2 container is needed.

It runs two kinds of move:

- **PTP** (point to point): every joint goes to its target, and the tool follows
  a curve.
- **Straight line:** the tool follows a straight line to a pose.

.. list-table:: Robot Option or MoveIt2?
   :header-rows: 1
   :widths: 30 35 35

   * -
     - Robot Option
     - :doc:`MoveIt2 <moveit2_integration>`
   * - Obstacle avoidance
     - No
     - Yes
   * - Kinematics solved by
     - WMX3 engine
     - ``move_group``
   * - Commands
     - ``/wmx/robot/*`` services
     - ``FollowJointTrajectory``, ``/wmx/moveit2/*`` services
   * - Units
     - Degrees and mm
     - Radians and metres
   * - Containers
     - WMX R2
     - WMX R2 and manipulator
   * - Modes
     - HIL and real
     - Simulation, HIL and real

.. warning::

   The Robot Option does not know about obstacles. Check that the path is clear
   before every move.

Architecture
------------

.. mermaid::
   :caption: Robot Option: motion (blue) and feedback (green)
   :zoom:

   flowchart TB
       APP["Your application or<br/>wros ros2 service call"]
       PARAM["Robot parameter file<br/>links, limits, speeds"]

       subgraph WMXR2["WMX R2 container"]
           RON["<b>Robot Option</b><br/>wmx_robot_option_node"]
           KIN["WMX3 kinematics<br/>PTP · straight line"]
           ENGINE["WMX3 engine<br/>real-time cycle"]
           JSB["<b>JSB</b><br/>joint_state_broadcaster"]
       end

       STATUS["/wmx/robot/status<br/>tool pose and motion state"]
       DRIVES["Servo drives"]
       STATES["/joint_states, 100 Hz<br/>in radians"]

       APP -->|"/wmx/robot/start_motion<br/>joint target or tool pose"| RON
       PARAM -->|"read at startup"| RON
       RON --> KIN
       KIN -->|"axis motion<br/>in degrees"| ENGINE
       ENGINE <--->|"EtherCAT"| DRIVES

       RON --> STATUS
       ENGINE -->|"encoder<br/>feedback"| JSB
       JSB --> STATES

       classDef user fill:#f1f5f9,stroke:#475569,color:#0f172a
       classDef plan fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a5f
       classDef jog fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12
       classDef state fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
       classDef engine fill:#0f172a,stroke:#334155,stroke-width:2px,color:#ffffff

       class APP,PARAM,DRIVES user
       class RON,KIN plan
       class JSB,STATES,STATUS state
       class ENGINE engine

       style WMXR2 fill:none,stroke:#94a3b8,stroke-dasharray:5 5

       linkStyle 0,2,3 stroke:#2563eb,stroke-width:2px
       linkStyle 5,6,7 stroke:#16a34a,stroke-width:2px

.. list-table:: WMX R2 nodes in this path
   :header-rows: 1
   :widths: 34 66

   * - Node
     - Role
   * - ``wmx_robot_option_node``
     - Serves ``/wmx/robot/*``, passes each move to the WMX3 kinematics and
       publishes ``/wmx/robot/status``
   * - ``joint_state_broadcaster`` (**JSB**)
     - Switches the servos on at startup, converts degrees to radians and
       publishes ``/joint_states``

JTC and JPC, the controllers that MoveIt2 uses, are **not** started. While
``wmx_robot_option_node`` is active it owns the axes, so the single-axis motion
services such as ``/wmx/axes/start_pos`` are refused.

.. warning::

   Never run the Robot Option launch and the manipulator launch at the same
   time. They need different axis units, and nothing stops
   ``/wmx/robot/start_motion`` while a manipulator controller is active.

Setup
-----

The launch takes three files. Each supported arm has its own set:

.. list-table::
   :header-rows: 1
   :widths: 24 38 38

   * - Launch argument
     - CR3A file
     - What it holds
   * - ``config_file``
     - ``cr3a_robot_option_config.yaml``
     - Node parameters
   * - ``wmx_param_file``
     - ``cr3a_wmx_parameters_deg.xml``
     - Axis settings, in **degrees**
   * - ``robot_param_file``
     - ``cr3a_robot_option_parameters.xml``
     - Robot model: links, joint limits and speeds

For the other arms, replace ``cr3a`` with ``ovr6048k1-v`` or ``nachi_mz07``.
There are no Robot Option files for the CR5A.

.. important::

   Always use the ``_deg.xml`` axis file. With the radian file that MoveIt2
   uses, every joint moves about 57 times too far, and the joint limits do not
   catch it.

The Robot Option runs free in renewable 6-hour sessions, the same as the WMX
engine. See :doc:`../licensing`.

Usage
-----

Start WMX R2 with the Robot Option. For HIL, use ``use_sim_time:=true`` and open
the HIL scene first:

.. code-block:: bash

   wros ros2 launch wmx_r2_package wmx_r2_robot_option.launch.py \
       use_sim_time:=false \
       'config_file:=$(ros2 pkg prefix --share wmx_r2_package)/example/cr3a_robot_option_config.yaml' \
       'wmx_param_file:=$(ros2 pkg prefix --share wmx_r2_package)/example/cr3a_wmx_parameters_deg.xml' \
       'robot_param_file:=$(ros2 pkg prefix --share wmx_r2_package)/example/cr3a_robot_option_parameters.xml'

Then send a small move from a second terminal. This one turns joint 3 by 5
degrees from where it is now:

.. code-block:: bash

   wros ros2 service call /wmx/robot/start_motion wmx_r2_message/srv/RobotStartMotion \
     '"{robot_id: 0, mode: 1, target_type: 0, path: 0,
       target_joint: [0.0, 0.0, 5.0, 0.0, 0.0, 0.0]}"'

The service answers when the move **starts**, not when it ends. Watch
``/wmx/robot/status`` and wait for ``motion_state: 0`` (idle) before you send the
next move.

For tool poses, straight-line moves, slowing down, stopping and error recovery,
follow :doc:`../examples/robot_option_motion`.

Key Interfaces
--------------

.. list-table::
   :header-rows: 1
   :widths: 48 52

   * - Name
     - Purpose
   * - ``/wmx/robot/start_motion``
     - Start a PTP or straight-line move
   * - ``/wmx/robot/stop_motion``
     - Stop the running move
   * - ``/wmx/robot/e_stop``, ``/wmx/robot/release_e_stop``
     - Software stop and its release. Not a safety function
   * - ``/wmx/robot/clear_motion_error``
     - Clear a motion error
   * - ``/wmx/robot/override_velocity_by_ratio``
     - Slow down or speed up moves
   * - ``/wmx/robot/set_tool_coordinate``, ``/wmx/robot/get_tool_coordinate``
     - Set or read the tool offset
   * - ``/wmx/robot/set_robot_param``, ``/wmx/robot/release_robot``
     - Load or release a robot model
   * - ``/wmx/robot/status``
     - Topic: joint values, tool pose, motion state and error code

See Also
--------

- :doc:`../examples/robot_option_motion` -- step-by-step HIL and real example
- :doc:`../api_reference/wmx_robot_option` -- every service, field and error
- :doc:`moveit2_integration` -- collision-aware planning
