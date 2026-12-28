Integration Scenarios
=====================

WMX R2 works with motion planners for robot arms (MoveIt2, Isaac cuMotion) and
mobile bases (Nav2). It can also move an arm with no planner at all (WMX3 Robot
Option), and you can connect your own planner or application.

.. rubric:: Planning Backend Selection

Use the decision tree below to find the right integration for your use case,
then follow the corresponding guide.

.. mermaid::
   :caption: Integration — which scenario fits your use case?
   :zoom:

   %%{init: {"theme": "base", "themeVariables": {"primaryColor": "#2563eb", "primaryTextColor": "#0f172a", "primaryBorderColor": "#1e40af", "lineColor": "#475569", "fontSize": "14px", "edgeLabelBackground": "#f1f5f9", "tertiaryColor": "#f1f5f9"}}}%%
   flowchart TD
       START([" What do I need? "])

       Q0{{"Robot arm or<br/>mobile base?"}}
       Q1{{"Who plans<br/>the motion?"}}
       Q2{{"NVIDIA GPU, and<br/>GPU planning or Nvblox<br/>obstacle avoidance?"}}

       R_NAV["**Nav2**<br/><br/>Mobile base<br/>Path planning · AMCL"]
       R_MV["**MoveIt2**<br/><br/>OMPL · CHOMP · Pilz<br/>MoveIt Servo · any hardware"]
       R_CU["**Isaac cuMotion**<br/><br/>GPU-accelerated<br/>AprilTag · Nvblox"]
       R_CP["**Custom Planner**<br/><br/>Your own algorithm<br/>FollowJointTrajectory"]
       R_CA["**Custom App**<br/><br/>WMX services direct<br/>Single-axis moves"]
       R_RO["**Robot Option**<br/><br/>PTP and straight line<br/>No planner container"]

       START --> Q0
       Q0 -->|"Mobile base"| R_NAV
       Q0 -->|"Robot arm"| Q1

       Q1 -->|"A ROS 2 planner"| Q2
       Q1 -->|"My own planner"| R_CP
       Q1 -->|"The WMX engine"| R_RO
       Q1 -->|"Nobody, I move<br/>single axes"| R_CA

       Q2 -->|"Yes"| R_CU
       Q2 -->|"No"| R_MV

       classDef startNode fill:#0f172a,stroke:#334155,stroke-width:3px,color:#fff,font-weight:bold
       classDef question fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a5f,font-weight:bold
       classDef moveit fill:#16a34a,stroke:#15803d,stroke-width:2px,color:#fff
       classDef cumotion fill:#2563eb,stroke:#1d4ed8,stroke-width:2px,color:#fff
       classDef custom fill:#ea580c,stroke:#c2410c,stroke-width:2px,color:#fff
       classDef customapp fill:#7c3aed,stroke:#6d28d9,stroke-width:2px,color:#fff
       classDef nav fill:#0d9488,stroke:#0f766e,stroke-width:2px,color:#fff
       classDef robotoption fill:#be185d,stroke:#9d174d,stroke-width:2px,color:#fff

       class START startNode
       class Q0,Q1,Q2 question
       class R_NAV nav
       class R_MV moveit
       class R_CU cumotion
       class R_CP custom
       class R_CA customapp
       class R_RO robotoption

Available integrations:

- :doc:`MoveIt2 <moveit2_integration>` -- standard ROS 2 motion planning through
  ``FollowJointTrajectory``, plus live jogging with MoveIt Servo
- :doc:`Isaac cuMotion <cumotion_integration>` -- GPU-accelerated,
  collision-aware planning on NVIDIA
- :doc:`Nav2 <nav2_integration>` -- navigation for differential-drive bases,
  executed on the wheels through ``/cmd_vel_safe``
- :doc:`Robot Option <robot_option_integration>` -- the WMX engine solves
  the kinematics and runs PTP and straight-line moves from ``/wmx/robot/*``
  service calls
- :doc:`Custom Planner <custom_planner>` -- send trajectories, or a live stream
  of joint targets, from your own algorithm
- :doc:`Custom Application <custom_application>` -- build ROS 2 apps on the WMX
  R2 actions, services and topics
- :doc:`Natural-Language and Vision Control <intelligence_integration>` -- drive
  the robot with a VLM/LLM through a FastAPI service, on top of MoveIt2

.. rubric:: What runs in each mode

The planner side is the same in every mode. What changes is who moves the
joints:

.. list-table::
   :header-rows: 1
   :widths: 20 45 35

   * - Mode
     - Who executes the motion
     - ``use_sim_time``
   * - Simulation
     - ``sim_bridge``, from the manipulator or navigation container. WMX R2 is
       not started.
     - ``true``
   * - HIL
     - WMX R2 on the WMX3 simulation platform. ``sim_bridge`` is not started.
     - ``true``
   * - Real
     - WMX R2 on the EtherCAT platform. ``sim_bridge`` is not started.
     - ``false``

.. important::

   Never run ``sim_bridge`` and WMX R2 together. Both take the same motion
   commands.

.. rubric:: Configuration files shipped per arm

.. list-table::
   :header-rows: 1
   :widths: 24 20 20 18 18

   * - Model
     - MoveIt2 and cuMotion
     - Nvblox obstacle avoidance
     - Robot Option
     - Gripper
   * - ``dobot_cr3a``
     - Yes
     - Yes
     - Yes
     - Yes
   * - ``dobot_cr5a``
     - Yes
     - --
     - --
     - --
   * - ``ovr6048k1-v``
     - Yes
     - --
     - Yes
     - --
   * - ``nachi_mz07``
     - Yes
     - --
     - Yes
     - --

The table shows which files exist, not what was tested on hardware. For that,
see :doc:`../try_your_robot/validated_hardware`. The mobile base is
``diffbot``.

The MoveIt2, cuMotion and Nav2 routes can also run through ``ros2_control``: the
``wmx_r2_control/WmxSystemHardware`` plugin exposes WMX3 axes to the standard
``controller_manager``. See :doc:`../api_reference/wmx_r2_control`.

.. toctree::
   :maxdepth: 2

   moveit2_integration
   cumotion_integration
   nav2_integration
   robot_option_integration
   custom_planner
   custom_application
   intelligence_integration
