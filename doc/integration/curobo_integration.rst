cuRoboV2 Reactive Obstacle Avoidance
====================================

Overview
--------

cuRoboV2 moves the end effector to a target pose and keeps avoiding obstacles
**while the arm moves**. A model predictive controller (MPC) runs at 20 Hz on
an obstacle map built live from a depth camera, and replans whenever the path
gets blocked. It does not go through MoveIt2: each MPC cycle publishes a full
``JointTrajectory`` that replaces the previous one, and WMX R2's
``dynamic_trajectory_controller`` streams it to the servos.

cuRoboV2 is provided by ``curobo_node.py`` in the
``movensys_manipulator_isaac_ros_config`` package of the
`movensys-manipulator <https://github.com/movensys/movensys-manipulator>`_
repository.

.. mermaid::
   :caption: cuRoboV2 command path

   flowchart LR
       UI["RViz cuRobo panel<br/>or MoveEef client"]
       CAM["Depth camera<br/>(Nvblox depth)"]
       CR["curobo_node.py<br/>IK + global plan + MPC 20 Hz"]
       DTC["dynamic_trajectory_controller"]
       WMX["WMX3 cyclic buffer<br/>(EtherCAT)"]
       SB["sim_bridge<br/>(simulation only)"]

       UI -->|"/curobo/move_eef, /curobo/command"| CR
       CAM -->|"depth + camera_info"| CR
       CR -->|"/dynamic_trajectory_controller/joint_trajectory"| DTC
       DTC --> WMX
       CR -.->|"same topic"| SB

How it works
------------

1. A target pose arrives as a ``MoveEef`` action goal on ``/curobo/move_eef``,
   or from the RViz cuRobo panel through the ``/curobo/command`` service.
2. IK and a global collision-free plan run on a worker thread.
3. The MPC follows that path at ``rate_hz`` (20 Hz) against an ESDF built from
   the depth camera. The arm itself is masked out of the depth image first.
4. Each MPC step is shaped into a jerk-limited ``JointTrajectory`` and
   published to ``dynamic_trajectory_controller``.
5. The path is checked against the live ESDF and replanned when it is
   blocked, when the MPC is pushed off it, or when progress stalls.

``dynamic_trajectory_controller`` keeps only the newest trajectory, uses its
``header.stamp`` to skip the part that already passed, and fills a WMX3 cyclic
buffer one position per engine cycle. See
:ref:`dynamic_trajectory_controller <dynamic-trajectory-controller>`.

Prerequisites
-------------

- An NVIDIA GPU with CUDA
- The ``movensys-manipulator`` container built with an Isaac ROS image
  (``MOVENSYS_ROS_VERSION=isaac-ros_4.1`` or ``isaac-ros_3.2``). Its
  Dockerfile installs cuRoboV2 at ``/opt/curobo_v2`` (``CUROBO_V2_PATH``);
  rebuild the image if it predates cuRoboV2.
- A depth camera for the obstacle map (``/image_nvblox/depth`` and
  ``/image_nvblox/camera_info`` by default)
- For HIL and the real robot, the WMX R2 manipulator launch with
  ``dynamic_trajectory_controller`` active

WMX R2 configuration
--------------------

The shipped manipulator configs already start and manage the controller. The
one value that must match is the topic:

.. code-block:: yaml

   dynamic_trajectory_controller:
     ros__parameters:
       joint_position_topic: /dynamic_trajectory_controller/joint_trajectory  # = cuRobo output_topic

Also list ``dynamic_trajectory_controller`` in ``motion_controllers`` of
``wmx_core_motion_node`` and in ``managed_nodes`` of
``wmx_lifecycle_manager_node``, as the shipped configs do.

.. important::

   Run cuRoboV2 and WMX R2 on the **same clock**: ``use_sim_time:=true`` on
   both (simulation and HIL) or on neither (real robot). With different
   clocks the stamp is more than ``max_stamp_offset`` off, the controller
   ignores it with a warning, and replans start late.

Running cuRoboV2
----------------

Commands run through the ``mros`` container helper. Start the robot side
first:

- **Simulation**: ``sim_bridge.launch.py use_sim_time:=true``. The bridge
  follows the cuRobo trajectory itself, so no WMX R2 node is needed.
- **HIL**: the WMX R2 manipulator launch with ``use_sim_time:=true``.
- **Real robot**: the WMX R2 manipulator launch.

Then launch cuRoboV2 (drop ``use_sim_time:=true`` on the real robot):

.. code-block:: bash

   mros ros2 launch movensys_manipulator_isaac_ros_config isaac_curobo.launch.py \
        use_sim_time:=true

This starts the camera and Nvblox depth pipeline, ``robot_state_publisher``,
``curobo_node.py`` and RViz with the cuRobo panel. Every start warms up IK and
the planner (CUDA graph capture, about 1 min); wait for the panel status to
leave "Waiting for curobo_node...".

**From RViz.** Drag the goal marker or pick a named state in **Goal**, then
**Plan** to preview, **Execute** to run the preview, or **Plan & Execute**.
**Stop** cancels the goal and holds the arm. **Live follow** makes the MPC
track the marker continuously.

**From a script.** Send ``MoveEef`` goals in order:

.. code-block:: bash

   mros ros2 launch movensys_manipulator_isaac_ros_config curobo_eef_client.launch.py \
        use_sim_time:=true

The poses (``[x, y, z, roll, pitch, yaw]`` in ``world_manipulator``) are in
``config/<MANIPULATOR_MODEL>/curobo_eef_client.yaml``.

Interfaces
----------

.. list-table::
   :header-rows: 1
   :widths: 38 30 32

   * - Name
     - Type
     - Purpose
   * - ``/curobo/move_eef``
     - ``MoveEef`` action
     - Target pose in; result with position / orientation error and the
       number of replans
   * - ``/curobo/command``
     - ``PlanningCommand`` service
     - RViz panel commands: ``plan``, ``execute``, ``plan_execute``,
       ``stop``, ``set_start``, ``set_goal``, ``live_follow``
   * - ``/curobo/planner_status``
     - ``PlannerStatus`` (latched)
     - Planner state for the panel
   * - ``/dynamic_trajectory_controller/joint_trajectory``
     - ``trajectory_msgs/JointTrajectory``
     - MPC output to WMX R2, 20 Hz
   * - ``/curobo/obstacles``, ``/curobo/planned_path``
     - ``visualization_msgs/Marker``
     - Obstacle voxels and planned path for RViz

The node's parameters (MPC, command shaping, replanning, camera map) are in
``config/<MANIPULATOR_MODEL>/curobo.yaml``.

Arbitration
-----------

``dynamic_trajectory_controller`` shares the arm axes with
``joint_trajectory_controller`` (MoveIt2) and ``joint_position_controller``
(MoveIt Servo). A planned MoveIt2 goal stops the cuRobo stream at once, and
the two stream controllers exclude each other through their latched
``stream_active`` topics. See :ref:`controller-arbitration`.

cuRoboV2 vs. cuMotion
---------------------

.. list-table::
   :header-rows: 1
   :widths: 24 38 38

   * - Aspect
     - cuRoboV2
     - cuMotion
   * - Planning
     - IK + global plan, then MPC at 20 Hz that keeps replanning
     - One plan per goal inside MoveIt2
   * - Obstacles
     - Live camera ESDF, reacts while the arm moves
     - Nvblox map at planning time
   * - Execution
     - ``dynamic_trajectory_controller`` (streamed)
     - ``joint_trajectory_controller`` (``FollowJointTrajectory``)
   * - Interface
     - ``MoveEef`` action, RViz cuRobo panel
     - ``moveit2_api`` services, MoveIt RViz plugin

See Also
--------

- :doc:`cumotion_integration` -- cuMotion inside MoveIt2
- :doc:`../api_reference/wmx_r2_package` -- ``dynamic_trajectory_controller``
  parameters
- The `movensys-manipulator <https://github.com/movensys/movensys-manipulator>`_
  walkthroughs ``7a`` (simulation), ``7b`` (HIL) and ``7c`` (real robot)
