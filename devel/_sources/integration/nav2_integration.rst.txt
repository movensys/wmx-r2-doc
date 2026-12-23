Nav2 Navigation (Mobile Base)
=============================

Overview
--------

Nav2 is the mobile-base counterpart to :doc:`moveit2_integration`. Where MoveIt2
plans arm trajectories, `Nav2 <https://docs.nav2.org/>`_ plans and follows paths
for a wheeled base. The
`movensys-navigation <https://github.com/movensys/movensys-navigation>`_
repository provides the ``movensys_navigation_nav2_config`` package, which wraps
Nav2 for a differential-drive base and executes the resulting velocity commands
on the wheels through the WMX R2 stack.

Nav2 produces a stream of velocity commands from a costmap-aware controller; WMX
turns those into wheel motion on a deterministic real-time cycle over EtherCAT.
As with the manipulator, the same configuration drives three execution modes:
pure **simulation** (Isaac Sim or Gazebo), **hardware-in-the-loop** (simulator
visuals with the real WMX runtime), and **real** base control.

Architecture
------------

Velocity commands go down to the wheels, and wheel odometry comes back up so
that Nav2 knows where the base is.

.. mermaid::
   :caption: Nav2 and WMX R2: navigation (blue), manual driving (orange) and feedback (green)
   :zoom:

   flowchart TB
       GOAL["Goal pose<br/>RViz or action"]
       LIDAR["LiDAR scan"]

       subgraph NAV["Navigation container"]
           LOC["Localization<br/>ekf_filter_node · amcl"]
           NAV2["Nav2<br/>planner_server<br/>controller_server"]
           SMOOTH["velocity_smoother"]
       end

       TELEOP["Keyboard<br/>teleop"]

       subgraph WMXR2["WMX R2 container"]
           DDC["<b>DDC</b><br/>differential_drive_controller"]
           ENGINE["WMX3 engine<br/>real-time cycle"]
           JSB["<b>JSB</b><br/>joint_state_broadcaster"]
       end

       ODOM["/odom_enc, 100 Hz<br/>to Localization"]
       STATES["/joint_states, 100 Hz<br/>to RViz robot model"]
       DRIVES["Wheel<br/>servo drives"]

       GOAL ---> NAV2
       NAV2 -->|"/cmd_vel_nav"| SMOOTH
       SMOOTH -->|"/cmd_vel_safe"| DDC
       TELEOP -->|"/cmd_vel_safe"| DDC
       DDC -->|"velocity->StartVel()"| ENGINE

       LIDAR --> LOC
       LIDAR -->|"obstacles"| NAV2
       LOC -->|"position"| NAV2
       DDC ---->|"wheel odometry<br/>from GetStatus()"| ODOM
       ENGINE -->|"GetStatus()"| JSB
       JSB --> STATES
       ENGINE <--->|"EtherCAT"| DRIVES

       classDef user fill:#f1f5f9,stroke:#475569,color:#0f172a
       classDef plan fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a5f
       classDef jog fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12
       classDef state fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
       classDef engine fill:#0f172a,stroke:#334155,stroke-width:2px,color:#ffffff

       class GOAL,LIDAR,TELEOP,DRIVES user
       class NAV2,SMOOTH,DDC plan
       class LOC,ODOM,JSB,STATES state
       class ENGINE engine

       style NAV fill:none,stroke:#94a3b8,stroke-dasharray:5 5
       style WMXR2 fill:none,stroke:#94a3b8,stroke-dasharray:5 5

       linkStyle 0,1,2,4 stroke:#2563eb,stroke-width:2px
       linkStyle 3 stroke:#ea580c,stroke-width:2px
       linkStyle 5,6,7,8,9,10 stroke:#16a34a,stroke-width:2px

.. list-table:: WMX R2 nodes in this path
   :header-rows: 1
   :widths: 34 66

   * - Node
     - Role
   * - ``differential_drive_controller`` (**DDC**)
     - Turns ``/cmd_vel_safe`` into left and right wheel speeds, and publishes
       wheel odometry on ``/odom_enc``
   * - ``joint_state_broadcaster`` (**JSB**)
     - Has the wheel servos switched on at startup and publishes
       ``/joint_states``

How one goal runs:

1. ``planner_server`` plans a path on the map, and ``controller_server`` follows
   it with velocity commands on ``/cmd_vel_nav``. Recovery moves from
   ``behavior_server`` use the same topic.
2. ``velocity_smoother`` limits the commands and sends them to
   ``/cmd_vel_safe``. Keyboard teleop publishes to this topic directly, so do
   not drive by hand while Nav2 is running a goal. See
   :doc:`../examples/manual_driving`.
3. DDC converts the ``TwistStamped`` into wheel speeds (from ``wheel_radius``
   and ``wheel_to_wheel``) and sends them to the engine with ``StartVel()``.
4. DDC reads the wheel speeds with ``GetStatus()`` and publishes ``/odom_enc``. The EKF turns it
   into ``/odom`` and the ``odom`` → ``base_link`` transform. It also uses
   ``/imu`` when an IMU driver publishes it; the launch files do not start one
   on a real base.
5. AMCL combines the odometry with the LiDAR scan
   (``/lidar_front_left_scan``) to find the base on the map. Nav2 uses the same
   scan to avoid obstacles.

.. note::

   The diagram shows HIL and real mode with the native controller. With
   ``ros2_control``, ``diff_drive_controller`` takes the place of DDC. In
   simulation, ``sim_bridge`` takes the place of WMX R2.

WMX3 API calls
--------------

This is what happens inside the WMX R2 container. All motion goes through the
``CoreMotion`` class of the WMX3 C++ API.

.. mermaid::
   :caption: Inside WMX R2: WMX3 API calls for startup (grey), driving (blue), fault stop (red) and feedback (green)
   :zoom:

   flowchart TB
       subgraph START["1. Startup, once"]
           ENG["wmx_engine_node<br/>CreateDevice()<br/>ImportAndSetAll()<br/>StartCommunication()"]
           SERVO["wmx_core_motion_node<br/>ClearAmpAlarm()<br/>SetServoOn()"]
       end

       CMD["/cmd_vel_safe<br/>TwistStamped"]

       subgraph DRIVE["2. DDC control step, 100 Hz"]
           CHECK["GetStatus()<br/>engineState<br/>servoOn · ampAlarm"]
           IK["Body speed to<br/>left and right wheel speed"]
           VEL["velocity->StartVel()<br/>one call per wheel"]
           ZERO["velocity->StartVel()<br/>speed 0"]
       end

       ENGINE["WMX3 engine<br/>and wheel drives"]

       subgraph FEED["3. Feedback, 100 Hz"]
           FB["DDC: GetStatus()<br/>actualVelocity"]
           JS["JSB: GetStatus()<br/>actualPos · actualVelocity"]
       end

       ODOM["/odom_enc<br/>/omega_enc"]
       STATES["/joint_states"]

       ENG --> SERVO
       SERVO --> CHECK
       CMD --> CHECK
       CHECK -->|"ready"| IK
       IK --> VEL
       CHECK -->|"fault"| ZERO
       VEL --> ENGINE
       ZERO --> ENGINE
       ENGINE --> FB
       ENGINE --> JS
       FB --> ODOM
       JS --> STATES

       classDef user fill:#f1f5f9,stroke:#475569,color:#0f172a
       classDef plan fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a5f
       classDef state fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
       classDef stop fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
       classDef engine fill:#0f172a,stroke:#334155,stroke-width:2px,color:#ffffff

       class ENG,SERVO,CMD user
       class CHECK,IK,VEL plan
       class ZERO stop
       class FB,JS,ODOM,STATES state
       class ENGINE engine

       style START fill:none,stroke:#94a3b8,stroke-dasharray:5 5
       style DRIVE fill:none,stroke:#94a3b8,stroke-dasharray:5 5
       style FEED fill:none,stroke:#94a3b8,stroke-dasharray:5 5

       linkStyle 2,3,4,6 stroke:#2563eb,stroke-width:2px
       linkStyle 5,7 stroke:#dc2626,stroke-width:2px
       linkStyle 8,9,10,11 stroke:#16a34a,stroke-width:2px

.. list-table:: WMX3 API calls with the native controller
   :header-rows: 1
   :widths: 27 35 38

   * - Node
     - WMX3 API call
     - Purpose
   * - ``wmx_engine_node``
     - ``WMX3Api::CreateDevice()``
     - Start the engine
   * -
     - ``CoreMotion::config->ImportAndSetAll()``
     - Load ``wmx_param_file``: gear ratio, direction and units of each wheel
   * -
     - ``WMX3Api::StartCommunication()``
     - Start EtherCAT communication
   * - DDC, JSB and ``wmx_core_motion_node``
     - ``WMX3Api::CreateDevice()``
     - Attach each node to the running engine
   * - ``wmx_core_motion_node``
     - ``CoreMotion::axisControl->ClearAmpAlarm()``
     - Clear drive alarms. JSB asks for this through
       ``/wmx/axes/clear_amp_alarm``
   * -
     - ``CoreMotion::axisControl->SetServoOn()``
     - Switch the wheel servos on. JSB asks for this through
       ``/wmx/axes/set_servo_on``
   * - DDC
     - ``CoreMotion::GetStatus()``
     - Check ``engineState``, ``servoOn`` and ``ampAlarm`` before each command,
       and read ``actualVelocity`` for the odometry
   * -
     - ``CoreMotion::velocity->StartVel()``
     - Set the speed of one wheel
   * - JSB
     - ``CoreMotion::GetStatus()``
     - Read ``actualPos`` and ``actualVelocity`` for ``/joint_states``
   * -
     - ``CoreMotion::axisControl->SetServoOn()``
     - Switch the servos off when JSB is deactivated

**How DDC fills in** ``StartVel()``. It sends one ``Velocity::VelCommand`` for
each wheel:

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Field
     - Value
   * - ``axis``
     - ``left_axis`` or ``right_axis``
   * - ``profile.type``
     - ``ProfileType::T::TimeAccTrapezoidal``
   * - ``profile.velocity``
     - Wheel speed, converted from rad/s to the axis unit
       (``wheel_velocity_unit``)
   * - ``profile.accTimeMilliseconds``
     - ``acc_time`` × 1000 (default 1000 ms)
   * - ``profile.decTimeMilliseconds``
     - ``dec_time`` × 1000 (default 1000 ms)

The wheel speeds come from the body speed, where *v* is ``linear.x``, *ω* is
``angular.z``, *r* is ``wheel_radius`` and *L* is ``wheel_to_wheel``:

.. code-block:: text

   left  = (2v - ωL) / 2r
   right = (2v + ωL) / 2r

- DDC calls ``StartVel()`` only when a wheel speed changes. The engine keeps the
  last speed until then.
- If no command arrives for ``cmd_vel_timeout``, DDC sends speed 0.
- If the engine is not communicating, or a wheel has an alarm or its servo is
  off, DDC sends speed 0 and waits until the fault is gone.

For the full description of each function, see
:doc:`../api_reference/wmx3_api`.

WMX R2 backends
---------------

The WMX side drives the base in either of two ways. Both use the same topics, so
the Nav2 side is identical either way.

.. list-table::
   :header-rows: 1
   :widths: 26 37 37

   * -
     - Native controller
     - ``ros2_control``
   * - Velocity command
     - DDC calls ``velocity->StartVel()``
     - ``WmxSystemHardware::write()`` calls ``velocity->StartVel()``
   * - Speed ramp
     - ``acc_time``, ``dec_time``: **1 s**
     - ``acc_time_ms``, ``dec_time_ms`` in the URDF: **1 ms**
   * - Feedback
     - DDC calls ``GetStatus()``
     - ``WmxSystemHardware::read()`` calls ``GetStatus()``
   * - Odometry from
     - Wheel speed (``actualVelocity``)
     - Wheel position (``actualPos``)
   * - Servo on
     - ``wmx_core_motion_node``, asked by JSB
     - ``WmxSystemHardware`` calls ``ClearAmpAlarm()`` and ``SetServoOn()``

.. warning::

   With ``ros2_control``, the wheels change speed almost at once. In normal
   driving ``velocity_smoother`` keeps the commands smooth, but keyboard teleop
   and the command timeout skip it, so the base can jerk or stop hard. Test with
   the wheels off the ground first.

.. note::

   WMX R2 runs in its own container and is launched with ``wros``; the Nav2
   stack runs in the ``movensys-navigation`` container and is launched with
   ``nros``. The two helpers are not interchangeable — ``wros`` runs as root,
   which the real-time launches require. Both containers must share the same
   ``ROS_DOMAIN_ID`` and ``RMW_IMPLEMENTATION``.

   The full launch arguments are in `wmx-r2/doc/launch_differential.md
   <https://github.com/movensys/wmx-r2/blob/main/doc/launch_differential.md>`_
   and :doc:`../api_reference/wmx_r2_package`.

.. tab-set::

   .. tab-item:: Native controller

      ``wmx_r2_package`` runs a native ``differential_drive_controller`` node
      that feeds velocity straight to the wheels, with the WMX ``StartVel``
      profile doing the acceleration and braking. This is the default used by
      the navigation examples.

      .. code-block:: bash

         wros ros2 launch wmx_r2_package wmx_r2_differential.launch.py \
             use_sim_time:=false \
             'config_file:=$(ros2 pkg prefix --share wmx_r2_package)/example/diffbot_differential_config.yaml' \
             'wmx_param_file:=$(ros2 pkg prefix --share wmx_r2_package)/example/diffbot_wmx_parameters.xml'

   .. tab-item:: ros2_control

      ``wmx_r2_control`` runs the standard
      ``diff_drive_controller/DiffDriveController`` on top of the
      ``WmxSystemHardware`` ``SystemInterface`` plugin. The controller is
      configured as a pure passthrough (velocity/acceleration/jerk limiters
      off).

      .. code-block:: bash

         wros ros2 launch wmx_r2_control wmx_r2_control_differential.launch.py \
             use_sim_time:=false \
             'config_file:=$(ros2 pkg prefix --share wmx_r2_package)/example/diffbot_differential_config.yaml' \
             'wmx_param_file:=$(ros2 pkg prefix --share wmx_r2_package)/example/diffbot_wmx_parameters.xml' \
             'urdf_file:=$(ros2 pkg prefix --share wmx_r2_control)/urdf/diffbot.wmx.urdf.xacro' \
             'controllers_file:=$(ros2 pkg prefix --share wmx_r2_control)/config/diffbot_controllers.yaml'

Setup
-----

The navigation stack runs inside the ``movensys-navigation`` Docker container.
Commands run through the ``nros`` container helper (the navigation counterpart
of ``mros``). Key environment variables:

.. list-table::
   :header-rows: 1
   :widths: 32 68

   * - Variable
     - Purpose
   * - ``ROS_DISTRO``
     - ``humble`` or ``jazzy`` (selects the matching Nav2 params file, since
       plugin names differ per distro)
   * - ``NAVIGATION_MODEL``
     - Base model, ``diffbot`` (selects the URDF, EKF, and Nav2 config)
   * - ``MOVENSYS_ROS_VERSION``
     - Container image: ``general``, ``isaac-ros_4.1`` or ``isaac-ros_3.2``
   * - ``CPU_ARCH``
     - ``x86-64`` or ``arm64``

See the `movensys-navigation <https://github.com/movensys/movensys-navigation>`_
repository for the full host setup and container build, and
:doc:`../examples/movensys_navigation_setup` for the example stack.

Running Nav2
------------

**Real base:** bring up the WMX base (one of the backends above), then start
Nav2:

.. code-block:: bash

   # 1. WMX base, from the WMX R2 container
   wros ros2 launch wmx_r2_package wmx_r2_differential.launch.py \
       use_sim_time:=false \
       'config_file:=$(ros2 pkg prefix --share wmx_r2_package)/example/diffbot_differential_config.yaml' \
       'wmx_param_file:=$(ros2 pkg prefix --share wmx_r2_package)/example/diffbot_wmx_parameters.xml'

   # 2. Nav2, from the navigation container:
   #    map_server + AMCL + planner/controller/BT servers + EKF + RViz
   nros ros2 launch movensys_navigation_nav2_config navigation.launch.py

**Hardware-in-the-loop (HIL):** open the HIL scene, then run the same two
commands with ``use_sim_time:=true`` on both. Set WMX3 to the simulation
platform first (:doc:`../getting_started/install_wmx_runtime`). Do not start
``sim_bridge``.

**Simulation:** WMX R2 is not used. The simulator bridge takes its place:

.. code-block:: bash

   nros ros2 launch movensys_navigation_nav2_config sim_bridge.launch.py use_sim_time:=true
   nros ros2 launch movensys_navigation_nav2_config navigation.launch.py use_sim_time:=true

Then set the start pose with **2D Pose Estimate** in RViz and send a goal:

.. code-block:: bash

   nros ros2 action send_goal /navigate_to_pose nav2_msgs/action/NavigateToPose \
     "{pose: {header: {frame_id: map}, pose: {position: {x: 8.0, y: 0.0, z: 0.0}, \
     orientation: {x: 0.0, y: 0.0, z: 0.0, w: 1.0}}}}"

Launch arguments of ``navigation.launch.py``, ``mapping.launch.py`` and
``base.launch.py``:

.. list-table::
   :header-rows: 1
   :widths: 28 14 58

   * - Argument
     - Default
     - Purpose
   * - ``use_sim_time``
     - ``false``
     - ``true`` in simulation and HIL. When ``false``, the launch also starts
       the sensor drivers of the real base.
   * - ``rsp``
     - ``true``
     - Set ``false`` when Gazebo or the ``ros2_control`` launch already
       publishes ``/robot_description``.
   * - ``use_cuvslam``
     - ``false``
     - Fuse Isaac ROS Visual SLAM (cuVSLAM) into the EKF next to the wheel
       odometry. Needs an ``isaac-ros_*`` image.

To drive by hand instead of planning, launch ``base.launch.py`` (EKF, robot
description and RViz) and run ``teleop_twist_keyboard`` with ``stamped:=true``
and ``cmd_vel`` remapped to ``/cmd_vel_safe``. The controller accepts only
``TwistStamped``. See :doc:`../examples/manual_driving`.

To build a map instead of navigating a known one, launch ``mapping.launch.py``
(SLAM Toolbox) in place of ``navigation.launch.py`` and drive the base manually.
The end-to-end walkthroughs — manual driving, SLAM mapping, and autonomous
navigation — are in :doc:`../examples/movensys_navigation`.

Key Interfaces
--------------

The topics between Nav2 and WMX R2. The values are the native
``differential_drive_controller`` settings (``diffbot`` defaults:
``wheel_radius`` 0.095 m, ``wheel_to_wheel`` 0.55 m, control ``rate`` 100 Hz).

.. list-table::
   :header-rows: 1
   :widths: 30 30 40

   * - Topic
     - Type
     - Purpose
   * - ``/cmd_vel_safe``
     - ``geometry_msgs/TwistStamped``
     - Base velocity input (from Nav2's ``velocity_smoother`` or teleop)
   * - ``/joint_states``
     - ``sensor_msgs/JointState``
     - Left/right wheel positions and velocities, from
       ``joint_state_broadcaster``
   * - ``/odom_enc``
     - ``nav_msgs/Odometry``
     - Encoder dead-reckoned odometry; feeds the localization EKF
   * - ``/odom``
     - ``nav_msgs/Odometry``
     - EKF-fused odometry that Nav2 consumes

A stale-command timeout (``cmd_vel_timeout``, default 0.25 s) zeroes the
wheels if no velocity command arrives, so a stalled planner stops the base. The
base slows down over ``dec_time`` (default 1.0 s) with the native controller,
and over 1 ms with ``ros2_control``.

.. warning::

   This is a functional software timer, not a safety function. It runs in a
   non-real-time ROS 2 node and has no redundancy, no monitoring, and no
   guaranteed stopping time. A physical base needs a separate emergency stop
   that removes drive power — see :doc:`../try_your_robot/safety`.

See Also
--------

- :doc:`moveit2_integration` -- the manipulator (arm) planning counterpart
- :doc:`../examples/movensys_navigation` -- manual driving, SLAM, and
  autonomous navigation walkthroughs
- The `movensys-navigation <https://github.com/movensys/movensys-navigation>`_
  repository for the full base configuration and Nav2 tuning
