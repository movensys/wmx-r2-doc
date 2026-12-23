Custom Planner Integration
===========================

Overview
--------

The WMX R2 application supports any motion planner that can send
trajectories via the standard ``FollowJointTrajectory`` action interface.
This allows integration of custom planners without modifying the WMX R2
nodes. A planner that computes its motion live can stream joint targets
instead; see `Streaming Joint Targets`_.

The architecture is:

.. code-block:: text

   ┌──────────────────────────┐
   │   Your Custom Planner    │
   │                          │
   │  1. Read /joint_states   │──── sensor_msgs/JointState (100 Hz)
   │  2. Compute trajectory   │
   │  3. Send action goal     │──── FollowJointTrajectory
   │  4. Wait for result      │
   └──────────────────────────┘
               │
               ▼
   ┌──────────────────────────────────────────────────────────┐
   │  joint_trajectory_controller                          │
   │                                                          │
   │  - Validates trajectory (max 1000 points)                │
   │  - Converts to WMX3 CSplinePos command                   │
   │  - Executes via AdvancedMotion API                       │
   │  - Reports error_code when all axes are in position      │
   └──────────────────────────────────────────────────────────┘
               │
               ▼
         EtherCAT → Servo Drives → Robot Motion

Replacing the Default Planner
------------------------------

MoveIt2 is the default planner, but you can replace it entirely. Any node
that implements the following two-step pattern can control the robot:

1. **Read current joint state** from ``/joint_states``
   (``sensor_msgs/msg/JointState``) -- published by ``joint_state_broadcaster``
   at 100 Hz

2. **Send trajectory goals** to the ``FollowJointTrajectory`` action server
   at ``/movensys_manipulator_arm_controller/follow_joint_trajectory``
   (``control_msgs/action/FollowJointTrajectory``)

No other setup is required. ``wmx_r2_manipulator.launch.py`` already starts the
trajectory controller, the joint state broadcaster and the general nodes.

The same action server runs when you launch an arm through ``ros2_control``, so
this page applies to both launches.

Interface Requirements
----------------------

The trajectory goal must contain:

- ``trajectory.joint_names``: every joint in the robot configuration, once each
  (``["joint1", "joint2", "joint3", "joint4", "joint5", "joint6"]``). The order
  is free: positions are matched to axes by name.
- ``trajectory.points[].positions``: target positions in radians for each
  waypoint (6 values per point)
- ``trajectory.points[].time_from_start``: timestamp for each waypoint

.. warning::

   The first point must be the arm's **current** position. The controller does
   not check it, and it does not check speed or acceleration either. A first
   point far from the real position, or times that are too short, can make the
   arm move very fast.

Constraints and Limitations
----------------------------

These constraints are enforced by the ``joint_trajectory_controller``
source code:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Constraint
     - Details
   * - Max waypoints
     - **1000** per trajectory (``kMaxTrajectoryPoints`` in source). Goals
       with more points, or with none, are aborted with ``INVALID_GOAL``.
   * - Joint names
     - An unknown, repeated or missing joint aborts the goal with
       ``INVALID_GOAL``.
   * - Min time interval
     - **1 ms** between the last two consecutive waypoints. If the final
       point is within 1 ms of the previous point, it is dropped.
   * - First point timing
     - The first point's ``time_from_start`` is forced to **zero** by the
       server, regardless of the value you set.
   * - Used fields
     - Only ``positions`` and ``time_from_start`` are passed to the WMX
       engine. The ``velocities``, ``accelerations``, and ``effort`` fields
       are logged but not used for motion -- the cubic spline interpolation
       is computed internally by WMX.
   * - Goal acceptance
     - A goal is **rejected** if the controller is not ``active``, or if
       another goal is still running after a 200 ms wait. Goals are not queued
       and do not replace a running goal.
   * - Free axes
     - An accepted goal waits up to **1 s** until MoveIt Servo streaming has
       stopped and every axis is idle. Otherwise it is aborted with
       ``INVALID_GOAL`` and nothing moves.
   * - Safety checks
     - No kinematic, collision, speed or acceleration check is made. Your
       planner must do this.
   * - Cancellation
     - Supported. The controller stops the axes and marks the goal canceled.
   * - Feedback
     - No intermediate feedback is published. The controller checks each axis's
       ``inPos`` status every 10 ms until all axes are in position.
   * - Errors
     - The reason is in ``error_string``. ``error_code`` is ``INVALID_GOAL``
       for a refused goal, or the WMX error code if the engine reports one.

See :doc:`../api_reference/ros2_actions` for the complete action interface
documentation.

Python Example: Custom Trajectory Generator
---------------------------------------------

This complete example reads the current joint positions, computes a simple
multi-point trajectory, sends it to the action server, and waits for the
result.

.. code-block:: python

   #!/usr/bin/env python3
   """Custom planner example: generate and execute a multi-point trajectory."""

   import rclpy
   from rclpy.action import ActionClient
   from rclpy.node import Node
   from sensor_msgs.msg import JointState
   from control_msgs.action import FollowJointTrajectory
   from trajectory_msgs.msg import JointTrajectoryPoint
   from builtin_interfaces.msg import Duration


   JOINT_NAMES = ['joint1', 'joint2', 'joint3', 'joint4', 'joint5', 'joint6']
   ACTION_NAME = '/movensys_manipulator_arm_controller/follow_joint_trajectory'


   class CustomPlanner(Node):
       def __init__(self):
           super().__init__('custom_planner')
           self._current_positions = None

           # Subscribe to joint states to know current position
           self._joint_sub = self.create_subscription(
               JointState, '/joint_states', self._joint_cb, 10
           )

           # Action client for trajectory execution
           self._action_client = ActionClient(
               self, FollowJointTrajectory, ACTION_NAME
           )

       def _joint_cb(self, msg):
           # Pick the arm joints by name. Some robots also publish gripper
           # joints on this topic.
           by_name = dict(zip(msg.name, msg.position))
           if all(name in by_name for name in JOINT_NAMES):
               self._current_positions = [by_name[n] for n in JOINT_NAMES]

       def wait_for_joint_state(self, timeout_sec=5.0):
           """Wait until we receive at least one joint state message."""
           self.get_logger().info('Waiting for /joint_states...')
           start = self.get_clock().now()
           while self._current_positions is None:
               rclpy.spin_once(self, timeout_sec=0.1)
               elapsed = (self.get_clock().now() - start).nanoseconds / 1e9
               if elapsed > timeout_sec:
                   self.get_logger().error('Timeout waiting for /joint_states')
                   return False
           self.get_logger().info(
               f'Current positions: {self._current_positions}'
           )
           return True

       def generate_trajectory(self, target_positions, num_points=10,
                                total_time_sec=5.0):
           """Generate a linear interpolation trajectory.

           Args:
               target_positions: Target joint angles (6 values, radians).
               num_points: Number of intermediate waypoints.
               total_time_sec: Total trajectory duration.

           Returns:
               List of JointTrajectoryPoint objects.
           """
           start = self._current_positions
           points = []
           for i in range(num_points + 1):
               t = i / num_points
               positions = [
                   s + t * (e - s) for s, e in zip(start, target_positions)
               ]
               time_sec = t * total_time_sec
               sec = int(time_sec)
               nanosec = int((time_sec - sec) * 1e9)

               pt = JointTrajectoryPoint()
               pt.positions = positions
               pt.time_from_start = Duration(sec=sec, nanosec=nanosec)
               points.append(pt)

           return points

       def execute_trajectory(self, points):
           """Send trajectory to the action server and wait for result."""
           self.get_logger().info('Waiting for action server...')
           self._action_client.wait_for_server()

           goal = FollowJointTrajectory.Goal()
           goal.trajectory.joint_names = JOINT_NAMES
           goal.trajectory.points = points

           self.get_logger().info(
               f'Sending trajectory with {len(points)} points'
           )
           future = self._action_client.send_goal_async(goal)
           rclpy.spin_until_future_complete(self, future)

           goal_handle = future.result()
           if not goal_handle.accepted:
               self.get_logger().error('Goal rejected')
               return False

           self.get_logger().info('Goal accepted, executing...')
           result_future = goal_handle.get_result_async()
           rclpy.spin_until_future_complete(self, result_future)

           result = result_future.result().result
           if result.error_code == 0:
               self.get_logger().info('Trajectory executed successfully')
               return True
           else:
               self.get_logger().error(
                   f'Trajectory failed: error_code={result.error_code} '
                   f'{result.error_string}'
               )
               return False


   def main():
       rclpy.init()
       planner = CustomPlanner()

       if not planner.wait_for_joint_state():
           rclpy.shutdown()
           return

       # Define target: move joint1 by +0.3 rad, joint2 by -0.2 rad
       current = planner._current_positions
       target = list(current)
       target[0] += 0.3
       target[1] -= 0.2

       # Generate 10-point trajectory over 5 seconds
       points = planner.generate_trajectory(target, num_points=10,
                                             total_time_sec=5.0)
       planner.execute_trajectory(points)

       planner.destroy_node()
       rclpy.shutdown()


   if __name__ == '__main__':
       main()

.. warning::

   This example moves real motors. No collision checking is performed --
   ensure the robot workspace is clear before running.

Streaming Joint Targets
-----------------------

A planner that reacts live, such as a visual servoing loop or a learned policy,
cannot send a finished trajectory. Stream to ``joint_position_controller``
instead. This is the same input that MoveIt Servo uses.

.. list-table::
   :widths: 25 75

   * - **Topic**
     - ``/movensys_manipulator_arm_controller/joint_trajectory``
       (``joint_position_topic``)
   * - **Type**
     - ``trajectory_msgs/msg/JointTrajectory``
   * - **Rate**
     - One message every ``publish_period`` (default 0.025 s, 40 Hz)
   * - **Content**
     - All joint names and one point with ``positions`` in radians. Fill in
       ``velocities`` too: without them the controller uses zero, so the arm
       slows down at every point.

- Only the **last** point of each message is used, and its time stamp is
  ignored.
- Speed and acceleration are limited per joint by ``max_velocity`` and
  ``max_acceleration`` in the robot's YAML file.
- If no message arrives for ``stream_timeout`` (default 0.1 s), the arm slows
  down and stops.
- While a ``FollowJointTrajectory`` goal runs, streamed messages are ignored. A
  new goal stops a running stream at once.
- Use one source at a time. Do not stream while MoveIt Servo is sending
  commands.

Start the stream from the current joint position and move away from it in small
steps. Neither input checks for collisions.

Standalone Axis Control
-----------------------

For applications that do not use trajectory-based planning,
``wmx_core_motion_node`` provides direct axis control through **services**:

- ``/wmx/axes/start_pos`` — absolute move
  (``wmx_r2_message/srv/StartAxesPose``)
- ``/wmx/axes/start_mov`` — relative move
  (``wmx_r2_message/srv/StartAxesPose``)
- ``/wmx/axes/start_vel`` — constant velocity
  (``wmx_r2_message/srv/StartAxesVelocity``)
- ``/wmx/axes/start_jog`` — dead-man jog
  (``wmx_r2_message/srv/StartAxesVelocity``)
- ``/wmx/axes/stop`` — controlled stop (``wmx_r2_message/srv/SetAxes``)

These bypass the action server and drive the motors through
``CoreMotion::StartPos()``, ``StartMov()``, ``StartVel()``, and
``StartJog()``, with trapezoidal velocity profiles.

.. important::

   They are **mutually exclusive with a running controller.** While
   any controller listed in ``motion_controllers`` is ``active``, every one of
   these except ``stop`` answers ``success: false``. For an arm that is **both**
   ``joint_trajectory_controller`` and ``joint_position_controller``. If your
   planner drives the axes directly, deactivate both through
   ``/wmx/lifecycle/set_node_state``, or drop them from ``managed_nodes`` in
   the config YAML.

See :doc:`custom_application` for Python examples using direct axis control,
and :doc:`../api_reference/ros2_services` for every field and the startup
sequence.

See Also
--------

- :doc:`../api_reference/ros2_actions` -- the ``FollowJointTrajectory`` contract
- :doc:`../api_reference/ros2_topics` -- topic formats, QoS, and rates
- :doc:`../api_reference/ros2_services` -- every service and the startup sequence
- :doc:`custom_application` -- Building custom applications with code examples
- :doc:`moveit2_integration` -- MoveIt2 configuration
