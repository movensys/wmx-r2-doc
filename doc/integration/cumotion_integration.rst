Isaac cuMotion Accelerated Planning
=====================================

Overview
--------

NVIDIA Isaac cuMotion provides GPU-accelerated trajectory planning as an
alternative to the default MoveIt2 OMPL planners. It plugs into MoveIt2 as the
planning pipeline, so the rest of the stack is unchanged: planned trajectories
still come from the ``moveit2_api`` services and execute on the WMX
``joint_trajectory_controller``. OMPL stays loaded as a second pipeline.
cuMotion is provided by the
``movensys_manipulator_isaac_ros_config`` package in the
`movensys-manipulator <https://github.com/movensys/movensys-manipulator>`_
repository.

Prerequisites
-------------

- An NVIDIA GPU with CUDA (NVIDIA desktop GPU or Jetson)
- Isaac ROS prerequisites (see the
  `Isaac ROS getting-started guide <https://nvidia-isaac-ros.github.io/getting_started/index.html>`_)
- The ``movensys-manipulator`` container built with an Isaac ROS image, i.e.
  ``MOVENSYS_ROS_VERSION=isaac-ros_4.1`` (Jazzy) or ``isaac-ros_3.2`` (Humble)
- For Isaac Sim scenes, the
  `movensys-simulation <https://github.com/movensys/movensys-simulation>`_ repo

See :doc:`moveit2_integration` for the shared MoveIt2 setup and the ``mros``
container workflow.

Running cuMotion
----------------

.. important::

   ``isaac_cumotion.launch.py`` **replaces** ``moveit.launch.py``. It starts
   its own ``move_group``, ``robot_state_publisher``, RViz, MoveIt Servo, and
   the ``moveit2_api`` services, with the cuMotion planner in place of OMPL.
   Do not run both — they would fight over ``move_group``.

   Every walkthrough in ``movensys-manipulator`` offers them as step **3a**
   (OMPL) or step **3b** (cuMotion), never both.

Commands run through the ``mros`` container helper.

**Real robot:** start WMX R2 first, exactly as in :doc:`moveit2_integration`
(step 1), then:

.. code-block:: bash

   # Isaac cuMotion: move_group with the cuMotion planner, plus the
   # moveit2_api services
   mros ros2 launch movensys_manipulator_isaac_ros_config isaac_cumotion.launch.py

   # Run a trajectory
   mros ros2 launch movensys_manipulator_moveit_config trajectory_test.launch.py

**Hardware-in-the-loop (HIL):** start WMX R2 with ``use_sim_time:=true`` on the
WMX3 simulation platform, then run the two commands above with
``use_sim_time:=true``. Do not start ``sim_bridge``.

**Simulation:** WMX R2 is not used. The simulator bridge takes its place:

.. code-block:: bash

   mros ros2 launch movensys_manipulator_moveit_config sim_bridge.launch.py use_sim_time:=true
   mros ros2 launch movensys_manipulator_isaac_ros_config isaac_cumotion.launch.py \
        use_sim_time:=true
   mros ros2 launch movensys_manipulator_moveit_config trajectory_test.launch.py \
        use_sim_time:=true

Add ``rsp:=false`` when the robot description is already published by Gazebo
or by ``ros2_control``. ``trajectory_test.launch.py`` has waypoints for
``dobot_cr3a`` and ``dobot_cr5a`` only.

Obstacle Avoidance (Nvblox)
---------------------------

For collision-aware planning against a live depth reconstruction, use the
combined cuMotion + Nvblox launch together with the obstacle-avoidance demo. It
starts cuMotion itself, so do not run ``isaac_cumotion.launch.py`` as well:

.. code-block:: bash

   mros ros2 launch movensys_manipulator_isaac_ros_config \
        isaac_cumotion_nvblox.launch.py
   mros ros2 launch movensys_manipulator_moveit_config \
        obstacle_avoidance.launch.py

Start WMX R2 (HIL, real) or ``sim_bridge`` (simulation) first, as above, and add
``use_sim_time:=true`` to both commands in simulation and HIL. The Nvblox and
obstacle-avoidance configuration is for ``dobot_cr3a`` only.

Additional Isaac ROS launch files include ``isaac_apriltag.launch.py``,
``isaac_nvblox.launch.py``, and ``isaac_cumotion_apriltag.launch.py`` (cuMotion
and AprilTag in one launch). To combine AprilTag with obstacle avoidance, run
``isaac_cumotion_nvblox.launch.py`` and ``isaac_apriltag.launch.py`` together.

cuMotion vs. MoveIt2 OMPL
-------------------------

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Aspect
     - cuMotion
   * - Planning pipeline
     - GPU-accelerated default planner inside MoveIt2, in place of OMPL
   * - Execution
     - Same ``moveit2_api`` services and WMX ``joint_trajectory_controller``
   * - Best for
     - Collision-constrained planning, obstacle avoidance with Nvblox
   * - Hardware
     - Requires an NVIDIA GPU and an Isaac ROS image

See Also
--------

- :doc:`moveit2_integration` -- MoveIt2 setup and the ``/wmx/moveit2/*`` API
- :doc:`../examples/examples` -- end-to-end manipulator examples
- The `movensys-manipulator <https://github.com/movensys/movensys-manipulator>`_
  repository for the AprilTag, Nvblox, and YOLO walkthroughs
