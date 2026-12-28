MoveIt2 Motion Planning
========================

Overview
--------

MoveIt2 is the primary motion-planning integration for WMX R2. The
`movensys-manipulator <https://github.com/movensys/movensys-manipulator>`_
repository provides the ``movensys_manipulator_moveit_config`` package, which
wraps MoveIt2 with a high-level service API and executes the planned motion on
the robot through the WMX R2 stack.

MoveIt2 produces collision-aware, time-parameterized trajectories; WMX runs
them on a deterministic real-time cycle. The same configuration drives three
execution modes: pure **simulation** (Isaac Sim or Gazebo), **hardware-in-the-loop**
(simulator visuals with the real WMX runtime), and **real** robot control over
EtherCAT.

Architecture
------------

There are two ways to move the arm. A **planned move** goes through
``move_group`` and ``joint_trajectory_controller`` (JTC). **Live jogging** goes
through MoveIt Servo and ``joint_position_controller`` (JPC).

.. mermaid::
   :caption: MoveIt2 and WMX R2: planned moves (blue), live jogging (orange) and feedback (green)
   :zoom:

   flowchart TB
       APP["Your application"]

       subgraph MAN["Manipulator container"]
           API["moveit2_api<br/>/wmx/moveit2/*"]
           MG["move_group<br/>OMPL · CHOMP · Pilz"]
           SERVO["MoveIt Servo<br/>servo_node"]
       end

       subgraph WMXR2["WMX R2 container"]
           JTC["<b>JTC</b><br/>joint_trajectory_controller<br/>cubic spline"]
           JPC["<b>JPC</b><br/>joint_position_controller<br/>cyclic buffer"]
           GRIP["gripper_controller<br/>/wmx/set_gripper"]
           ARB{{"JTC or JPC,<br/>one at a time"}}
           ENGINE["WMX3 engine<br/>real-time cycle"]
           JSB["<b>JSB</b><br/>joint_state_broadcaster"]
       end

       DRIVES["Servo drives<br/>and I/O"]
       STATES["/joint_states, 100 Hz<br/>to move_group<br/>and MoveIt Servo"]

       APP --> API
       API --> MG
       MG -->|"FollowJointTrajectory<br/>whole trajectory"| JTC
       JTC --> ARB

       APP ---> SERVO
       SERVO -->|"JointTrajectory<br/>one point every 25 ms"| JPC
       JPC --> ARB

       ARB --> ENGINE
       GRIP -->|"output bit"| ENGINE
       ENGINE -->|"encoder<br/>feedback"| JSB
       ENGINE <--->|"EtherCAT"| DRIVES
       JSB --> STATES

       classDef user fill:#f1f5f9,stroke:#475569,color:#0f172a
       classDef plan fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a5f
       classDef jog fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12
       classDef state fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
       classDef engine fill:#0f172a,stroke:#334155,stroke-width:2px,color:#ffffff

       class APP,GRIP,DRIVES,ARB user
       class API,MG,JTC plan
       class SERVO,JPC jog
       class JSB,STATES state
       class ENGINE engine

       style MAN fill:none,stroke:#94a3b8,stroke-dasharray:5 5
       style WMXR2 fill:none,stroke:#94a3b8,stroke-dasharray:5 5

       linkStyle 0,1,2,3 stroke:#2563eb,stroke-width:2px
       linkStyle 4,5,6 stroke:#ea580c,stroke-width:2px
       linkStyle 9,11 stroke:#16a34a,stroke-width:2px

.. list-table:: WMX R2 nodes in this path
   :header-rows: 1
   :widths: 34 66

   * - Node
     - Role
   * - ``joint_trajectory_controller`` (**JTC**)
     - Runs a whole planned trajectory as one cubic spline and reports the
       result to ``move_group``
   * - ``joint_position_controller`` (**JPC**)
     - Turns the MoveIt Servo stream into one command per engine cycle, within
       the speed and acceleration limits of each joint
   * - ``joint_state_broadcaster`` (**JSB**)
     - Switches the servos on at startup and publishes ``/joint_states``
   * - ``gripper_controller``
     - Opens and closes the gripper. Started only with ``use_gripper:=true``

JTC and JPC drive the same axes, so only one moves them at a time. They agree
through two topics, ``/moveit2_trajectory/execution_active`` and
``/joint_position_controller/stream_active``. A planned move always wins: JPC
stops its stream, and JTC starts once the axes are idle. See
:ref:`controller-arbitration`.

The launch also starts the engine, core motion, I/O, EtherCAT and lifecycle
manager nodes. See :doc:`../api_reference/wmx_r2_package`.

.. note::

   The diagram shows HIL and real mode. In simulation, ``sim_bridge`` takes the
   place of WMX R2.

The ``moveit2_api`` node (in ``movensys_manipulator_moveit_config``) hosts
a MoveIt2 ``MoveGroupInterface`` client and exposes simple pose/joint services
under ``/wmx/moveit2/``. For each request it:

1. Sets a joint or Cartesian target on the move group.
2. Plans with the default MoveIt2 pipeline (OMPL), or computes a Cartesian path
   for straight-line moves. A Cartesian move fails if the full path cannot be
   computed.
3. Applies the velocity and acceleration scaling from ``moveit2_client.yaml``
   (``vel_scale``, ``acc_scale``). Cartesian paths are timed with Time-Optimal
   Trajectory Generation (TOTG).
4. Executes it: ``move_group`` sends one ``FollowJointTrajectory`` goal to the
   WMX ``joint_trajectory_controller``, which runs it on the servos.

``moveit.launch.py`` loads three pipelines: ``ompl``, ``chomp`` and
``pilz_industrial_motion_planner``. It also starts RViz and MoveIt Servo (see
`Live jogging with MoveIt Servo`_).

The gripper is not part of this node. Call ``/wmx/set_gripper``, which WMX R2
serves, directly.

Setup
-----

The MoveIt2 integration runs inside the ``movensys-manipulator`` Docker
container. After cloning the repository and configuring the host environment,
enter the container with the ``mros`` helper. Key environment variables:

.. list-table::
   :header-rows: 1
   :widths: 32 68

   * - Variable
     - Purpose
   * - ``ROS_DISTRO``
     - ``humble`` or ``jazzy``
   * - ``MANIPULATOR_MODEL``
     - ``dobot_cr3a``, ``dobot_cr5a``, ``ovr6048k1-v`` or ``nachi_mz07``
       (selects the MoveIt config)
   * - ``MOVENSYS_ROS_VERSION``
     - Container image: ``general``, ``intel-xpu``, ``isaac-ros_4.1`` (Jazzy)
       or ``isaac-ros_3.2`` (Humble)
   * - ``CPU_ARCH``
     - ``x86-64`` or ``arm64``

See the `movensys-manipulator README
<https://github.com/movensys/movensys-manipulator>`_ for the full host setup,
CycloneDDS buffer tuning, and container build steps.

Running MoveIt2
---------------

Two containers are involved: WMX R2 runs in its own and is launched with
``wros`` (as root, for real-time scheduling); MoveIt2 runs in the
``movensys-manipulator`` container and is launched with ``mros``. Both need
the same ``ROS_DOMAIN_ID`` and ``RMW_IMPLEMENTATION``.

**Real robot:**

.. code-block:: bash

   # 1. WMX R2, from the WMX R2 container (Dobot CR3A shown)
   wros ros2 launch wmx_r2_package wmx_r2_manipulator.launch.py \
       use_sim_time:=false \
       'config_file:=$(ros2 pkg prefix --share wmx_r2_package)/example/cr3a_manipulator_config.yaml' \
       'wmx_param_file:=$(ros2 pkg prefix --share wmx_r2_package)/example/cr3a_wmx_parameters.xml' \
       use_gripper:=true

   # 2. MoveIt2 (move_group + the moveit2_api services), from the
   #    manipulator container
   mros ros2 launch movensys_manipulator_moveit_config moveit.launch.py

   # 3. Run a trajectory test, or send your own service calls
   mros ros2 launch movensys_manipulator_moveit_config trajectory_test.launch.py

For another robot, change the ``cr3a`` prefix in both file names to ``cr5a``,
``ovr6048k1-v`` or ``nachi_mz07``, and set ``MANIPULATOR_MODEL`` to match. Leave
out ``use_gripper:=true``: only the CR3A example has a gripper configured. All
launch commands, including the ``ros2_control`` ones, are in
`launch_manipulator.md
<https://github.com/movensys/wmx-r2/blob/main/doc/launch_manipulator.md>`_.

**Hardware-in-the-loop (HIL):** open the HIL scene, then run the same three
commands with ``use_sim_time:=true`` on each one, including the WMX R2 launch.
Set WMX3 to the simulation platform first
(:doc:`../getting_started/install_wmx_runtime`). Do not start ``sim_bridge``.

**Simulation:** WMX R2 is not used. The simulator bridge takes its place:

.. code-block:: bash

   mros ros2 launch movensys_manipulator_moveit_config sim_bridge.launch.py use_sim_time:=true
   mros ros2 launch movensys_manipulator_moveit_config moveit.launch.py use_sim_time:=true
   mros ros2 launch movensys_manipulator_moveit_config trajectory_test.launch.py use_sim_time:=true

.. note::

   - Add ``rsp:=false`` to ``moveit.launch.py`` when the robot description is
     already published by Gazebo or by the ``ros2_control`` launch.
   - ``trajectory_test.launch.py`` has waypoints for ``dobot_cr3a`` and
     ``dobot_cr5a`` only. For the other robots it stops with an error, so move
     them with the services below or from RViz.

Service API
-----------

The ``moveit2_api`` node exposes these services. Pose services use
``movensys_manipulator_moveit_config/srv/MovePose`` (``pos`` = XYZ metres,
``ori`` = roll/pitch/yaw radians); joint services use ``MoveJoints``.

.. list-table::
   :header-rows: 1
   :widths: 45 30 25

   * - Service
     - Type
     - Purpose
   * - ``/wmx/moveit2/get_eef_pose``
     - ``GetEefPose``
     - Read the current end-effector pose (``pos`` + ``rpy``)
   * - ``/wmx/moveit2/absolute_base_eef_cartesian``
     - ``MovePose``
     - Cartesian move to an absolute pose (base frame)
   * - ``/wmx/moveit2/relative_base_eef_cartesian``
     - ``MovePose``
     - Cartesian move by a relative offset (base frame)
   * - ``/wmx/moveit2/relative_tool_eef_cartesian``
     - ``MovePose``
     - Cartesian move by a relative offset (tool frame)
   * - ``/wmx/moveit2/absolute_base_eef_joint_movement``
     - ``MovePose``
     - Plan to a pose target in joint space (base frame)
   * - ``/wmx/moveit2/joint_movement``
     - ``MoveJoints``
     - Absolute joint-space move
   * - ``/wmx/moveit2/relative_joint_movement``
     - ``MoveJoints``
     - Relative (incremental) joint-space move

Each move service answers after the motion has finished, with ``success`` and
``message``. Moves run one at a time.

The node also publishes the end-effector pose at 100 Hz:
``/wmx/moveit2/eef_pose`` (``geometry_msgs/PoseStamped``) and
``/wmx/moveit2/eef_rpy`` (``geometry_msgs/Vector3Stamped``, roll/pitch/yaw in
radians).

Examples
--------

Read the current end-effector pose:

.. code-block:: bash

   mros ros2 service call /wmx/moveit2/get_eef_pose \
        movensys_manipulator_moveit_config/srv/GetEefPose

The pose and joint values below are for the CR3A. Check them against your robot
and workspace before you run them.

Absolute Cartesian move (base frame):

.. code-block:: bash

   mros ros2 service call /wmx/moveit2/absolute_base_eef_cartesian \
        movensys_manipulator_moveit_config/srv/MovePose \
        '"{pos: [-0.158, -0.071, 0.346], ori: [3.14159265, 0.0, -3.14159265]}"'

Absolute joint move:

.. code-block:: bash

   mros ros2 service call /wmx/moveit2/joint_movement \
        movensys_manipulator_moveit_config/srv/MoveJoints \
        '"{joint_names: [joint1, joint2, joint3, joint4, joint5, joint6], joint_values: [0.0, 0.0, -1.57, 0.0, 1.57, 0.0]}"'

Close the gripper (``false`` opens it). WMX R2 must be launched with
``use_gripper:=true``:

.. code-block:: bash

   mros ros2 service call /wmx/set_gripper std_srvs/srv/SetBool '"{data: true}"'

Live jogging with MoveIt Servo
------------------------------

The services above plan a full move first. To move the arm continuously, for
example from a keyboard or a VR controller, use MoveIt Servo, which
``moveit.launch.py`` and ``isaac_cumotion.launch.py`` both start:

.. code-block:: bash

   mros ros2 run movensys_manipulator_moveit_config keyboard_teleop

In simulation and HIL, add ``--ros-args -p use_sim_time:=true``. Press ``j`` for
joint, ``t`` for Cartesian or ``p`` for pose mode, then jog.

Servo streams joint targets to
``/movensys_manipulator_arm_controller/joint_trajectory``. The WMX
``joint_position_controller`` turns them into a command for every engine cycle
and limits the speed and acceleration of each joint.

A planned move has priority over jogging. When a planned move starts, the servo
stream is **stopped at once**, not slowed down. See
:ref:`controller-arbitration`.

The `API examples
<https://github.com/movensys/movensys-manipulator/blob/main/doc/3d_api_example.md>`_
show the Servo topics, and `Quest teleoperation
<https://github.com/movensys/movensys-manipulator/blob/main/doc/quest_servo_teleop.md>`_
covers the VR controller (CR3A).

Trajectory Execution
--------------------

The WMX ``joint_trajectory_controller`` receives the whole planned trajectory
and executes it with cubic spline interpolation
(``AdvancedMotion::StartCSplinePos()``) on a deterministic real-time cycle.
See :doc:`custom_planner` for the limits that apply to a trajectory.

See Also
--------

- :doc:`cumotion_integration` -- GPU-accelerated planning with Isaac cuMotion
- :doc:`nav2_integration` -- the mobile-base (Nav2) counterpart to this page
- :doc:`custom_application` -- drive the ``/wmx/moveit2/*`` services from your
  own code
- The `movensys-manipulator <https://github.com/movensys/movensys-manipulator>`_
  repository for the full trajectory, AprilTag, Nvblox, and YOLO walkthroughs
