ROS2 Topics
============

WMX R2 keeps its topic surface small on purpose. Commands are services and
actions; topics carry only streamed data — feedback going out, and
trajectory or velocity streams coming in.

Topic summary
-------------

.. list-table::
   :header-rows: 1
   :widths: 32 12 30 26

   * - Topic (default name)
     - Dir
     - Type
     - Node
   * - ``/wmx/axes/status``
     - pub
     - ``wmx_r2_message/msg/AxesStatus``
     - ``wmx_core_motion_node``
   * - ``/joint_states``
     - pub
     - ``sensor_msgs/msg/JointState``
     - ``joint_state_broadcaster``
   * - ``/isaacsim/joint_command``
     - pub
     - ``sensor_msgs/msg/JointState``
     - ``joint_state_broadcaster``
   * - ``/gazebo_position_controller/commands``
     - pub
     - ``std_msgs/msg/Float64MultiArray``
     - ``joint_state_broadcaster``
   * - ``/moveit2_trajectory/execution_active``
     - pub / sub
     - ``std_msgs/msg/Bool``
     - ``joint_trajectory_controller`` / ``joint_position_controller``,
       ``dynamic_trajectory_controller``
   * - ``/joint_position_controller/stream_active``
     - pub / sub
     - ``std_msgs/msg/Bool``
     - ``joint_position_controller`` / ``joint_trajectory_controller``,
       ``dynamic_trajectory_controller``
   * - ``/dynamic_trajectory_controller/stream_active``
     - pub / sub
     - ``std_msgs/msg/Bool``
     - ``dynamic_trajectory_controller`` / ``joint_trajectory_controller``,
       ``joint_position_controller``
   * - ``/servo_node/delta_joint_cmds``
     - pub
     - ``control_msgs/msg/JointJog``
     - ``joint_trajectory_controller``
   * - ``/movensys_manipulator_arm_controller/joint_trajectory``
     - sub
     - ``trajectory_msgs/msg/JointTrajectory``
     - ``joint_position_controller``
   * - ``/dynamic_trajectory_controller/joint_trajectory``
     - sub
     - ``trajectory_msgs/msg/JointTrajectory``
     - ``dynamic_trajectory_controller``
   * - ``/cmd_vel_safe``
     - sub
     - ``geometry_msgs/msg/TwistStamped``
     - ``differential_drive_controller``
   * - ``/odom_enc``
     - pub
     - ``nav_msgs/msg/Odometry``
     - ``differential_drive_controller``
   * - ``/omega_enc``
     - pub
     - ``sensor_msgs/msg/JointState``
     - ``differential_drive_controller``
   * - ``/omega_cmd``
     - pub
     - ``sensor_msgs/msg/JointState``
     - ``differential_drive_controller``
   * - ``/wmx/robot/status``
     - pub
     - ``wmx_r2_message/msg/RobotStatus``
     - ``wmx_robot_option_node``

.. important::

   **Every one of these names is a node parameter, not a hard-coded string.**
   The names above are the values in the shipped configuration files. They
   resolve as *absolute* names, so launching a node inside a ROS namespace
   does **not** namespace them — override the topic parameters explicitly for
   multi-robot setups.

   Topics also exist only while the owning node is ``active``: an inactive
   lifecycle node publishes and subscribes nothing.

Where the data flows
--------------------

.. mermaid::
   :caption: Manipulator topic and action flow

   flowchart LR
       MG["MoveIt2<br/>move_group"]
       SV["MoveIt Servo"]
       CR["cuRoboV2 MPC"]
       JTC["joint_trajectory_controller"]
       JPC["joint_position_controller"]
       DTC["dynamic_trajectory_controller"]
       JSB["joint_state_broadcaster"]
       WMX["WMX3 engine<br/>(EtherCAT)"]
       RSP["robot_state_publisher<br/>RViz, MoveIt"]
       SIM["Isaac Sim / Gazebo"]

       MG -->|"FollowJointTrajectory (action)"| JTC
       SV -->|"/…/joint_trajectory"| JPC
       CR -->|"/dynamic_trajectory_controller/joint_trajectory"| DTC
       JTC -->|"StartCSplinePos"| WMX
       JPC -->|"cyclic buffer"| WMX
       DTC -->|"cyclic buffer"| WMX
       JTC -.->|"/moveit2_trajectory/execution_active"| JPC & DTC
       JPC -.->|"/joint_position_controller/stream_active"| JTC & DTC
       DTC -.->|"/dynamic_trajectory_controller/stream_active"| JTC & JPC
       JTC -.->|"/servo_node/delta_joint_cmds (zero)"| SV
       WMX -->|"encoder"| JSB
       JSB -->|"/joint_states"| RSP
       JSB -->|"/isaacsim/joint_command<br/>/gazebo_position_controller/commands"| SIM

Manipulator feedback
--------------------

/joint_states
^^^^^^^^^^^^^

Published by ``joint_state_broadcaster``. This is the topic MoveIt2,
``robot_state_publisher``, and RViz consume.

.. list-table::
   :widths: 28 72

   * - **Type**
     - ``sensor_msgs/msg/JointState``
   * - **Parameter**
     - ``encoder_joint_topic``
   * - **Rate**
     - ``joint_feedback_rate`` (Hz; ``100`` in both shipped configs)
   * - **QoS**
     - default reliable, depth 1

Content:

- ``name`` — ``joint_name`` followed by ``gripper_joint_name``
- ``position`` — the WMX ``actualPos`` of each axis, unconverted unless the
  axis is listed in ``degree_to_radian_axes`` or ``rpm_to_radian_axes``
- ``velocity`` — the servo's ``actualVelocity``, not a derivative of position
- ``effort`` — not filled in
- ``header.stamp`` — the node clock

.. note::

   By default joint values pass through with no scaling: one axis user unit
   must equal one radian at the joint, set on the WMX side in the axis
   parameter XML. Degree-scaled (denominator 360) and rpm-scaled
   (denominator 60) axes are converted back to rad and rad/s when listed in
   ``degree_to_radian_axes`` or ``rpm_to_radian_axes``. There is no
   gear-ratio or offset parameter. See :ref:`other-axis-units`.

The timer period is ``1000 / joint_feedback_rate`` truncated to whole
milliseconds, so prefer rates that divide 1000 — 100, 125, 200, 250, 500. A
value of 0 or less falls back to 100 Hz with a warning.

Gripper state comes from a single I/O **bit**, so it is two-valued: the
broadcaster reports ``gripper_close_value`` or ``gripper_open_value``, never
anything in between.

.. code-block:: bash

   wros ros2 topic echo /joint_states
   wros ros2 topic hz /joint_states      # should match joint_feedback_rate

Simulator mirrors
^^^^^^^^^^^^^^^^^

The same feedback is republished for a digital twin. Both are optional and
off when their parameter is empty.

.. list-table::
   :header-rows: 1
   :widths: 34 22 44

   * - Topic (parameter)
     - Type
     - Notes
   * - ``/isaacsim/joint_command``
       (``isaacsim_joint_topic``)
     - ``JointState``
     - Same content as ``/joint_states`` but with a **zero header stamp** —
       it is published before the stamp is filled in. Isaac consumes
       positions by name, not by time.
   * - ``/gazebo_position_controller/commands``
       (``gazebo_position_joint_topic``)
     - ``Float64MultiArray``
     - Joint **positions** only, ordered by
       ``gazebo_position_joint_axes``, gripper values appended last.
   * - (``gazebo_velocity_joint_topic``)
     - ``Float64MultiArray``
     - Joint **velocities**, ordered by ``gazebo_velocity_joint_axes``.
       Continuous joints need this, not positions.

``gazebo_position_joint_axes`` and ``gazebo_velocity_joint_axes`` list axis
numbers taken from ``joint_axes``, in the order the Gazebo controller lists
its own ``joints:``. ``gripper_joint_name`` entries come from an I/O bit
rather than an axis, so they cannot be listed there — they are appended
automatically.

/wmx/axes/status
^^^^^^^^^^^^^^^^

Published by ``wmx_core_motion_node``. This is the raw per-axis view: the
diagnostic topic, not the MoveIt one.

.. list-table::
   :widths: 28 72

   * - **Type**
     - ``wmx_r2_message/msg/AxesStatus``
   * - **Rate**
     - ``axes_status_rate`` (default ``100`` Hz)

.. code-block:: text

   std_msgs/Header header
   bool[]    amp_alarm
   bool[]    servo_on
   bool[]    home_done
   bool[]    home_switch
   bool[]    negative_ls
   bool[]    positive_ls
   bool[]    motion_complete
   float64[] pos_cmd
   float64[] velocity_cmd
   float64[] actual_pos
   float64[] actual_velocity
   float64[] actual_torque

Every array is parallel and indexed by axis. ``pos_cmd`` is what the engine
was told to do; ``actual_pos`` is what the encoder reports. The difference
between them is the following error.

.. code-block:: bash

   wros ros2 topic echo /wmx/axes/status --once
   wros ros2 topic echo /wmx/axes/status --field amp_alarm

.. _controller-arbitration:

Controller arbitration topics
-----------------------------

``joint_trajectory_controller`` (planned motion),
``joint_position_controller`` (streamed servo motion) and
``dynamic_trajectory_controller`` (replanned cuRoboV2 trajectory) can command
the same axes. Only one may move them at a time. They agree through three
latched topics:

- **Planned motion wins.** When a ``move_group`` goal starts, both stream
  controllers stop their stream at once.
- **The two streams exclude each other.** Each stream controller ignores its
  input while the other one's ``stream_active`` is ``true``, and stops its
  own stream when the other one starts.
- **The planned goal waits for the axes to be free.** Before it starts,
  ``joint_trajectory_controller`` waits up to **1 s** until both streams are
  closed and every axis is idle. If that does not happen, it aborts the goal
  with ``INVALID_GOAL`` and nothing moves.
- **No motion starts on a busy axis.** A stream controller does not open a
  stream while any axis is still moving. It tries again on the next message,
  so right after a planned goal the first few messages can be skipped.

.. code-block:: bash

   # See who owns the axes right now
   wros ros2 topic echo /moveit2_trajectory/execution_active --once
   wros ros2 topic echo /joint_position_controller/stream_active --once
   wros ros2 topic echo /dynamic_trajectory_controller/stream_active --once

/moveit2_trajectory/execution_active
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. list-table::
   :widths: 28 72

   * - **Type**
     - ``std_msgs/msg/Bool``
   * - **QoS**
     - **transient_local**, depth 1 — latched, so a controller that starts
       late still sees the current value
   * - **Published by**
     - ``joint_trajectory_controller``
   * - **Subscribed by**
     - ``joint_position_controller``, ``dynamic_trajectory_controller``

``true`` while a planned goal runs. When it turns ``true``, both stream
controllers stop an open stream right away (no smooth stop) and ignore every
incoming message until it turns ``false`` again.

/joint_position_controller/stream_active
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. list-table::
   :widths: 28 72

   * - **Type**
     - ``std_msgs/msg/Bool``
   * - **QoS**
     - **transient_local**, depth 1 — latched
   * - **Published by**
     - ``joint_position_controller``
   * - **Subscribed by**
     - ``joint_trajectory_controller``, ``dynamic_trajectory_controller``

``true`` while ``joint_position_controller`` owns the axes: from the moment
it opens a stream until the stream has stopped and closed. A planned goal
waits for ``false`` before it moves the arm, and
``dynamic_trajectory_controller`` ignores its input until then.

/dynamic_trajectory_controller/stream_active
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. list-table::
   :widths: 28 72

   * - **Type**
     - ``std_msgs/msg/Bool``
   * - **QoS**
     - **transient_local**, depth 1 — latched
   * - **Published by**
     - ``dynamic_trajectory_controller``
   * - **Subscribed by**
     - ``joint_trajectory_controller``, ``joint_position_controller``

``true`` while ``dynamic_trajectory_controller`` owns the axes. A planned goal
waits for ``false`` before it moves the arm. When it turns ``true``,
``joint_position_controller`` stops its stream and ignores Servo messages
until it turns ``false``.

/servo_node/delta_joint_cmds
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

``control_msgs/msg/JointJog``, depth 10. On **every** goal exit path —
success, abort, or cancel — ``joint_trajectory_controller`` publishes a
zero-velocity jog for the goal's joint names, so MoveIt Servo does not
resume with a stale delta. The name is hard-coded, not a parameter.

Streamed trajectory input
-------------------------

/movensys_manipulator_arm_controller/joint_trajectory
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. list-table::
   :widths: 28 72

   * - **Type**
     - ``trajectory_msgs/msg/JointTrajectory``
   * - **Parameter**
     - ``joint_position_topic`` (``joint_trajectory_topic`` in older
       releases)
   * - **QoS**
     - default, depth 10

The streaming path from MoveIt Servo into ``joint_position_controller``.
**Only the last point of each message is used** — this is a target to follow,
not a trajectory to queue.

Each message becomes a 25 ms segment that the node writes into a WMX3 cyclic
buffer, one position per engine cycle. The node keeps a small amount of motion
queued ahead, limits speed and acceleration per joint, and adds a smooth stop
when messages stop arriving. See
:ref:`joint_position_controller <joint-position-controller>` in
:doc:`wmx_r2_package` for the parameters.

.. warning::

   If your YAML still uses the old name ``joint_trajectory_topic``, the node
   ignores it and listens on ``/joint_position_topic/no_param``. Servo then
   moves nothing and no error is shown. Rename the key to
   ``joint_position_topic``.

/dynamic_trajectory_controller/joint_trajectory
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. list-table::
   :widths: 28 72

   * - **Type**
     - ``trajectory_msgs/msg/JointTrajectory``
   * - **Parameter**
     - ``joint_position_topic`` of ``dynamic_trajectory_controller``
   * - **QoS**
     - default, depth 10
   * - **Producer**
     - cuRoboV2 MPC (``curobo_node.py`` in ``movensys-manipulator``), 20 Hz

The replanning path into ``dynamic_trajectory_controller``. **The whole
trajectory is used**, and each message replaces the one running. Fill
``positions``, ``velocities`` and ``time_from_start``, and stamp
``header.stamp`` with the time of point 0 so the node can skip the part that
already passed. See
:ref:`dynamic_trajectory_controller <dynamic-trajectory-controller>` in
:doc:`wmx_r2_package` for the parameters.

Differential drive topics
-------------------------

``differential_drive_controller`` drives two EtherCAT wheel axes with
CoreMotion ``StartVel`` and exposes the Nav2 contract. Every topic below is
in m/s and rad/s whatever the axis scaling; with
``wheel_velocity_unit: "rpm"`` the node converts at the WMX boundary.

.. mermaid::
   :caption: Differential-drive data flow

   flowchart LR
       NAV["Nav2 / teleop"] -->|"/cmd_vel_safe (TwistStamped)"| DDC["differential_drive_controller"]
       DDC -->|"StartVel"| WMX["WMX3 engine"]
       WMX -->|"actualVelocity"| DDC
       DDC -->|"/odom_enc"| EKF["robot_localization EKF"]
       DDC -->|"/omega_enc, /omega_cmd"| MON["monitoring / recording"]
       EKF -->|"odom → base_link TF"| NAV

.. list-table::
   :header-rows: 1
   :widths: 24 10 26 40

   * - Topic (parameter)
     - Dir
     - Type
     - Content
   * - ``/cmd_vel_safe``
       (``cmd_vel_topic``)
     - sub
     - ``geometry_msgs/msg/TwistStamped``
     - ``twist.linear.x`` [m/s] and ``twist.angular.z`` [rad/s].
       **TwistStamped is mandatory** by message type; the header stamp is
       not read.
   * - ``/odom_enc``
       (``encoder_odometry_topic``)
     - pub
     - ``nav_msgs/msg/Odometry``
     - Pose dead-reckoned over the loop ``dt``; twist from
       ``actualVelocity``. The EKF ``odom0`` input.
   * - ``/omega_enc``
       (``encoder_omega_topic``)
     - pub
     - ``sensor_msgs/msg/JointState``
     - ``velocity = [left, right]`` wheel angular velocity [rad/s], measured.
   * - ``/omega_cmd``
       (``cmd_omega_topic``)
     - pub
     - ``sensor_msgs/msg/JointState``
     - ``velocity = [left, right]`` wheel angular velocity **command** — the
       last target sent to ``StartVel``. Monitoring only.
   * - ``/tf`` (``odom_frame`` → ``base_frame``)
     - pub
     - TF
     - Only when ``publish_tf: true``.

All four publish at ``rate`` (default 100 Hz). ``position`` and ``effort``
are left empty on both ``JointState`` topics.

.. warning::

   Keep ``publish_tf`` at its ``false`` default whenever a localization EKF
   owns the ``odom → base_link`` transform, which is the case as soon as an
   IMU is configured. Two publishers on the same TF edge produce a base that
   jumps.

.. note::

   ``cmd_vel_timeout`` (default 0.25 s) forces the wheel target to zero if
   no command arrives in that window. Freshness is measured against
   **arrival** time on this node's clock. The stop decelerates over
   ``dec_time`` (seconds), so it is not an emergency stop.

   Both loop timers are wall timers, but the odometry ``dt`` comes from the
   ROS clock. A paused ``/clock`` under ``use_sim_time`` freezes the pose and
   also disables the stale-command stop.

Checking topics at runtime
--------------------------

.. code-block:: bash

   wros ros2 topic list                       # only active nodes appear
   wros ros2 topic info /joint_states -v      # publishers, subscribers, QoS
   wros ros2 topic hz /joint_states           # confirm the feedback rate
   wros ros2 topic echo /wmx/axes/status --once

If a topic is missing, check the node's lifecycle state before anything
else:

.. code-block:: bash

   wros ros2 service call /wmx/lifecycle/get_node_states wmx_r2_message/srv/GetNodeStates

See also
--------

- :doc:`ros2_services` -- engine, lifecycle, axis, I/O, and EtherCAT services
- :doc:`ros2_actions` -- the ``FollowJointTrajectory`` action
- :doc:`wmx_r2_message` -- ``AxesStatus`` and the service definitions
- :doc:`wmx_robot_option` -- ``/wmx/robot/status`` and the motion state codes
- :doc:`../integration/nav2_integration` -- how the differential topics wire into Nav2
