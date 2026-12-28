Building Custom Applications
=============================

Overview
--------

The WMX R2 packages expose standard ROS2 interfaces (actions, services, and
topics) that any ROS2 node can interact with. You can build custom applications
in **Python** or **C++** that control the robot without modifying the WMX R2
source code.

The system is designed for EtherCAT servo
drives. The ROS2 interface layer is independent of the specific robot model --
only the configuration files and WMX parameter files are robot-specific.

There are three approaches to controlling the robot:

1. **High-level pose/joint services** -- Call the ``/wmx/moveit2/*`` services
   provided by the ``moveit2_api`` node in
   `movensys-manipulator <https://github.com/movensys/movensys-manipulator>`_
   for MoveIt2-planned Cartesian and joint moves (see
   :doc:`moveit2_integration`). This is the simplest option when MoveIt2 is
   running.
2. **Trajectory-based** -- Send a full trajectory to the
   ``FollowJointTrajectory`` action server (used by MoveIt2 and custom
   planners)
3. **Direct axis control** -- Call the ``/wmx/axes/*`` services to move single
   axes, with no planner

To move a whole arm to a joint target or tool pose without MoveIt2, use the
Robot Option services instead: see :doc:`robot_option_integration`.

Prerequisites
-------------

Before building a custom application:

- WMX R2 packages are installed and built
  (see :doc:`../getting_started/index`)
- The WMX R2 nodes are running (either the manipulator launch or
  the general launch)
- You run ROS 2 commands through ``wros``, which sources the workspace inside
  the WMX R2 container for you
- You have a basic understanding of ROS2 actions, services, and topics

**Running the examples on this page.** The host folder
``~/workspaces/movensys_ws/src/wmx-r2`` is mounted in the WMX R2 container. Save
a script there and run it with ``wros``:

.. code-block:: bash

   wros python3 /home/admin/workspaces/movensys_ws/src/wmx-r2/<script>.py

Available Interfaces
--------------------

.. list-table:: Actions
   :header-rows: 1
   :widths: 40 35 25

   * - Name
     - Type
     - Node
   * - ``/movensys_manipulator_arm_controller/follow_joint_trajectory``
     - ``control_msgs/action/FollowJointTrajectory``
     - ``joint_trajectory_controller``

.. list-table:: Key Services
   :header-rows: 1
   :widths: 30 30 40

   * - Name
     - Type
     - Purpose
   * - ``/wmx/engine/get_engine_status``
     - ``std_srvs/srv/Trigger``
     - Query engine state
   * - ``/wmx/lifecycle/get_node_states``
     - ``wmx_r2_message/srv/GetNodeStates``
     - Check which nodes are ``active``
   * - ``/wmx/set_gripper``
     - ``std_srvs/srv/SetBool``
     - Close (``true``) or open (``false``) the gripper. Needs
       ``use_gripper:=true`` at launch
   * - ``/wmx/axes/set_servo_on``
     - ``wmx_r2_message/srv/SetAxes``
     - Enable/disable servos
   * - ``/wmx/axes/start_pos`` / ``start_mov``
     - ``wmx_r2_message/srv/StartAxesPose``
     - Absolute / relative single-axis move
   * - ``/wmx/axes/start_vel`` / ``start_jog``
     - ``wmx_r2_message/srv/StartAxesVelocity``
     - Constant velocity / dead-man jog
   * - ``/wmx/axes/stop``
     - ``wmx_r2_message/srv/SetAxes``
     - Decelerate to a stop; never blocked

.. important::

   **Single-axis motion is a service call, not a topic publish.** There is no
   motion topic. And while a controller listed in ``motion_controllers`` is
   ``active``, ``start_pos``, ``start_mov``, ``start_vel``, ``start_jog``, and
   ``start_home`` all answer ``success: false`` — the controller owns the
   axes. An application that plans should go through the
   ``FollowJointTrajectory`` action, not through these.

.. list-table:: Key Topics
   :header-rows: 1
   :widths: 30 30 15 25

   * - Name
     - Type
     - Rate
     - Purpose
   * - ``/joint_states``
     - ``sensor_msgs/msg/JointState``
     - 100 Hz
     - Current joint positions and velocities
   * - ``/wmx/axes/status``
     - ``wmx_r2_message/msg/AxesStatus``
     - 100 Hz
     - Detailed axis status (alarms, limits, torques)
   * - ``/moveit2_trajectory/execution_active``
     - ``std_msgs/msg/Bool``
     - On change
     - Latched: true while a planned goal is running
   * - ``/joint_position_controller/stream_active``
     - ``std_msgs/msg/Bool``
     - On change
     - Latched: true while MoveIt Servo is moving the arm

For complete field-level documentation, see :doc:`../api_reference/ros2_actions`,
:doc:`../api_reference/ros2_services`, and :doc:`../api_reference/ros2_topics`.

Python Example: Send a Trajectory
-----------------------------------

This example creates a ROS2 Python node that sends a two-point trajectory to
the ``FollowJointTrajectory`` action server. It reads the current position from
``/joint_states``, uses it as the first point, and moves one joint by 0.2 rad.

.. warning::

   Always start a trajectory from the arm's current position. The controller
   does not check the first point, so a fixed value such as all zeros can make
   the arm move very fast.

.. code-block:: python

   #!/usr/bin/env python3
   """Send a joint trajectory to the WMX R2 joint_trajectory_controller."""

   import rclpy
   from rclpy.action import ActionClient
   from rclpy.node import Node
   from action_msgs.msg import GoalStatus
   from builtin_interfaces.msg import Duration
   from control_msgs.action import FollowJointTrajectory
   from sensor_msgs.msg import JointState
   from trajectory_msgs.msg import JointTrajectoryPoint

   JOINT_NAMES = ['joint1', 'joint2', 'joint3', 'joint4', 'joint5', 'joint6']


   class TrajectoryClient(Node):
       def __init__(self):
           super().__init__('trajectory_client')
           self._current = None
           self.create_subscription(
               JointState, '/joint_states', self._joint_cb, 10
           )
           self._client = ActionClient(
               self,
               FollowJointTrajectory,
               '/movensys_manipulator_arm_controller/follow_joint_trajectory'
           )

       def _joint_cb(self, msg):
           by_name = dict(zip(msg.name, msg.position))
           if all(name in by_name for name in JOINT_NAMES):
               self._current = [by_name[name] for name in JOINT_NAMES]

       def current_position(self):
           """Wait for /joint_states and return the arm joints in radians."""
           self._current = None
           while self._current is None:
               rclpy.spin_once(self)
           return self._current

       def move_to(self, start, target, duration_sec):
           """Move from start (the current position) to target."""
           if not self._client.wait_for_server(timeout_sec=10.0):
               self.get_logger().error('Action server not available')
               return False

           goal = FollowJointTrajectory.Goal()
           goal.trajectory.joint_names = JOINT_NAMES
           goal.trajectory.points = [
               JointTrajectoryPoint(
                   positions=start,
                   time_from_start=Duration(sec=0)),
               JointTrajectoryPoint(
                   positions=target,
                   time_from_start=Duration(sec=duration_sec)),
           ]

           future = self._client.send_goal_async(goal)
           rclpy.spin_until_future_complete(self, future)
           goal_handle = future.result()
           if not goal_handle.accepted:
               self.get_logger().error(
                   'Goal rejected: controller inactive or another goal running'
               )
               return False

           result_future = goal_handle.get_result_async()
           rclpy.spin_until_future_complete(self, result_future)
           response = result_future.result()
           result = response.result
           # A canceled goal also has error_code SUCCESSFUL, so check the status
           if response.status == GoalStatus.STATUS_CANCELED:
               self.get_logger().warning('Trajectory canceled')
               return False
           if (response.status != GoalStatus.STATUS_SUCCEEDED or
                   result.error_code != FollowJointTrajectory.Result.SUCCESSFUL):
               self.get_logger().error(
                   f'Failed: {result.error_code} {result.error_string}'
               )
               return False
           self.get_logger().info('Trajectory executed successfully')
           return True


   def main():
       rclpy.init()
       client = TrajectoryClient()

       start = client.current_position()
       target = list(start)
       target[0] += 0.2                      # joint1, +0.2 rad (about 11 deg)
       client.move_to(start, target, duration_sec=3)

       client.destroy_node()
       rclpy.shutdown()


   if __name__ == '__main__':
       main()

**Run the example** (with the manipulator nodes already running):

.. code-block:: bash

   wros python3 /home/admin/workspaces/movensys_ws/src/wmx-r2/trajectory_client.py

.. warning::

   This sends real motion commands. Ensure the robot workspace is clear
   before running.

See :doc:`custom_planner` for every limit and for the reasons a goal is rejected
or aborted.

C++ Example: Send a Trajectory
-------------------------------

The same move in C++. It reads the current position first, then sends the goal
and waits for the result.

.. code-block:: cpp

   #include <algorithm>
   #include <chrono>
   #include <string>
   #include <vector>

   #include "control_msgs/action/follow_joint_trajectory.hpp"
   #include "rclcpp/rclcpp.hpp"
   #include "rclcpp/wait_for_message.hpp"
   #include "rclcpp_action/rclcpp_action.hpp"
   #include "sensor_msgs/msg/joint_state.hpp"

   using FollowJointTrajectory = control_msgs::action::FollowJointTrajectory;
   using namespace std::chrono_literals;

   int main(int argc, char ** argv)
   {
     rclcpp::init(argc, argv);
     auto node = rclcpp::Node::make_shared("trajectory_client_cpp");
     const std::vector<std::string> joints = {
       "joint1", "joint2", "joint3", "joint4", "joint5", "joint6"};

     // The trajectory must start from the current position
     sensor_msgs::msg::JointState state;
     if (!rclcpp::wait_for_message(state, node, "/joint_states", 5s)) {
       RCLCPP_ERROR(node->get_logger(), "No /joint_states received");
       return 1;
     }
     if (state.position.size() != state.name.size()) {
       RCLCPP_ERROR(
         node->get_logger(), "/joint_states has %zu names but %zu positions",
         state.name.size(), state.position.size());
       return 1;
     }
     std::vector<double> start;
     for (const auto & joint : joints) {
       const auto it = std::find(state.name.begin(), state.name.end(), joint);
       if (it == state.name.end()) {
         RCLCPP_ERROR(node->get_logger(), "%s not in /joint_states", joint.c_str());
         return 1;
       }
       start.push_back(state.position[it - state.name.begin()]);
     }
     std::vector<double> target = start;
     target[0] += 0.2;  // joint1, +0.2 rad

     auto client = rclcpp_action::create_client<FollowJointTrajectory>(
       node, "/movensys_manipulator_arm_controller/follow_joint_trajectory");
     if (!client->wait_for_action_server(10s)) {
       RCLCPP_ERROR(node->get_logger(), "Action server not available");
       return 1;
     }

     FollowJointTrajectory::Goal goal;
     goal.trajectory.joint_names = joints;
     goal.trajectory.points.resize(2);
     goal.trajectory.points[0].positions = start;
     goal.trajectory.points[0].time_from_start = rclcpp::Duration(0, 0);
     goal.trajectory.points[1].positions = target;
     goal.trajectory.points[1].time_from_start = rclcpp::Duration(3, 0);

     auto goal_future = client->async_send_goal(goal);
     if (rclcpp::spin_until_future_complete(node, goal_future) !=
       rclcpp::FutureReturnCode::SUCCESS)
     {
       return 1;
     }
     auto goal_handle = goal_future.get();
     if (!goal_handle) {
       RCLCPP_ERROR(node->get_logger(), "Goal rejected");
       return 1;
     }

     auto result_future = client->async_get_result(goal_handle);
     if (rclcpp::spin_until_future_complete(node, result_future) !=
       rclcpp::FutureReturnCode::SUCCESS)
     {
       return 1;
     }
     const auto wrapped = result_future.get();
     // A canceled goal also has error_code SUCCESSFUL, so check the result code
     const bool succeeded =
       wrapped.code == rclcpp_action::ResultCode::SUCCEEDED &&
       wrapped.result->error_code == FollowJointTrajectory::Result::SUCCESSFUL;
     if (succeeded) {
       RCLCPP_INFO(node->get_logger(), "Trajectory executed successfully");
     } else if (wrapped.code == rclcpp_action::ResultCode::CANCELED) {
       RCLCPP_WARN(node->get_logger(), "Trajectory canceled");
     } else {
       RCLCPP_ERROR(
         node->get_logger(), "Trajectory failed: %d %s",
         wrapped.result->error_code, wrapped.result->error_string.c_str());
     }
     rclcpp::shutdown();
     return succeeded ? 0 : 1;
   }

To build this in your own package, add these dependencies to your
``package.xml``:

.. code-block:: xml

   <depend>rclcpp</depend>
   <depend>rclcpp_action</depend>
   <depend>control_msgs</depend>
   <depend>sensor_msgs</depend>

And in ``CMakeLists.txt``:

.. code-block:: cmake

   find_package(rclcpp REQUIRED)
   find_package(rclcpp_action REQUIRED)
   find_package(control_msgs REQUIRED)
   find_package(sensor_msgs REQUIRED)

   add_executable(trajectory_client src/trajectory_client.cpp)
   ament_target_dependencies(trajectory_client
     rclcpp rclcpp_action control_msgs sensor_msgs)

   install(TARGETS trajectory_client DESTINATION lib/${PROJECT_NAME})

Python Example: Read Robot State
---------------------------------

This example subscribes to ``/joint_states`` and prints the current joint
positions. The ``joint_state_broadcaster`` node publishes this topic at 100 Hz
with the 6 arm joints. The CR3A config adds 2 gripper joints at the end.

.. code-block:: python

   #!/usr/bin/env python3
   """Subscribe to /joint_states and print joint positions."""

   import rclpy
   from rclpy.node import Node
   from sensor_msgs.msg import JointState


   class JointStateReader(Node):
       def __init__(self):
           super().__init__('joint_state_reader')
           self._sub = self.create_subscription(
               JointState, '/joint_states', self._callback, 10
           )

       def _callback(self, msg):
           # msg.name: joint1-6, plus picker_1_joint and picker_2_joint (CR3A)
           # msg.position: arm joints in radians
           # msg.velocity: arm joints in rad/s
           joint_positions = dict(zip(msg.name, msg.position))
           self.get_logger().info(
               f'Positions: ' +
               ', '.join(f'{n}={p:.4f}' for n, p in joint_positions.items())
           )


   def main():
       rclpy.init()
       node = JointStateReader()
       rclpy.spin(node)
       node.destroy_node()
       rclpy.shutdown()


   if __name__ == '__main__':
       main()

**Run the example:**

.. code-block:: bash

   wros python3 /home/admin/workspaces/movensys_ws/src/wmx-r2/joint_state_reader.py

Expected output on a CR3A (values depend on current robot position):

.. code-block:: text

   [joint_state_reader] Positions: joint1=0.0012, joint2=-0.3021, joint3=0.1500, joint4=0.0003, joint5=0.0998, joint6=-0.0001, picker_1_joint=0.0000, picker_2_joint=0.0000

Python Example: Check the Engine and Control the Gripper
---------------------------------------------------------

This example queries the engine status, then closes and opens the gripper. Launch
WMX R2 with ``use_gripper:=true``; without it ``/wmx/set_gripper`` does not
exist. For live axis diagnostics, subscribe to ``/wmx/axes/status``.

.. code-block:: python

   #!/usr/bin/env python3
   """Query engine status and control gripper."""

   import time

   import rclpy
   from rclpy.node import Node
   from std_srvs.srv import Trigger, SetBool


   class RobotController(Node):
       def __init__(self):
           super().__init__('robot_controller')
           self._status_client = self.create_client(
               Trigger, '/wmx/engine/get_engine_status'
           )
           self._gripper_client = self.create_client(
               SetBool, '/wmx/set_gripper'
           )

       def get_engine_status(self):
           """Query the WMX3 engine state."""
           self._status_client.wait_for_service()
           future = self._status_client.call_async(Trigger.Request())
           rclpy.spin_until_future_complete(self, future)
           result = future.result()
           self.get_logger().info(f'Engine status: {result.message}')
           return result.message

       def set_gripper(self, close: bool):
           """Open or close the gripper.

           Args:
               close: True to close, False to open.
           """
           self._gripper_client.wait_for_service()
           request = SetBool.Request()
           request.data = close
           future = self._gripper_client.call_async(request)
           rclpy.spin_until_future_complete(self, future)
           result = future.result()
           self.get_logger().info(
               f'Gripper: success={result.success}, {result.message}'
           )
           return result.success


   def main():
       rclpy.init()
       controller = RobotController()

       # Check engine is communicating
       status = controller.get_engine_status()
       if status != 'Communicating':
           controller.get_logger().error(
               f'Engine not ready (state: {status}). '
               'Launch the manipulator nodes first.'
           )
           rclpy.shutdown()
           return

       # Close gripper, wait, then open
       controller.set_gripper(close=True)
       time.sleep(2.0)
       controller.set_gripper(close=False)

       controller.destroy_node()
       rclpy.shutdown()


   if __name__ == '__main__':
       main()

Python Example: Move with MoveIt2
----------------------------------

When MoveIt2 is running (see :doc:`moveit2_integration`), call the
``/wmx/moveit2/*`` services. MoveIt2 plans a collision-free path from the current
position and sends it to the same ``FollowJointTrajectory`` action server.

.. code-block:: python

   #!/usr/bin/env python3
   """Move joints through the moveit2_api services."""

   import rclpy
   from rclpy.node import Node
   from movensys_manipulator_moveit_config.srv import MoveJoints


   def main():
       rclpy.init()
       node = Node('moveit2_example')
       client = node.create_client(
           MoveJoints, '/wmx/moveit2/relative_joint_movement'
       )
       if not client.wait_for_service(timeout_sec=10.0):
           node.get_logger().error('moveit2_api is not running')
           return

       request = MoveJoints.Request()
       request.joint_names = ['joint1']
       request.joint_values = [0.2]          # radians, relative
       future = client.call_async(request)
       rclpy.spin_until_future_complete(node, future)   # returns after the move

       result = future.result()
       node.get_logger().info(f'success={result.success} {result.message}')

       node.destroy_node()
       rclpy.shutdown()


   if __name__ == '__main__':
       main()

The service types live in the manipulator container, so save this script in
``~/workspaces/movensys_ws/src/movensys-manipulator`` and run it with ``mros``:

.. code-block:: bash

   mros python3 /home/admin/workspaces/movensys_ws/src/movensys-manipulator/moveit2_example.py

Direct Axis Control
--------------------

For applications that need single-axis motion without trajectory planning,
call the ``/wmx/axes/*`` services on ``wmx_core_motion_node``.

.. important::

   **These are services, not topics.** Every one of them returns
   ``success`` and a per-axis ``message``, and every one of them is refused
   while a controller listed in ``motion_controllers`` is ``active``. Read
   the response: a refused command moves nothing.

   Values are in **axis user units**, which come from the WMX parameter file.
   For the arm files used with MoveIt2 one unit is **1 rad**; for the
   ``*_deg.xml`` files it is 1 degree. See :ref:`other-axis-units`.

.. code-block:: python

   #!/usr/bin/env python3
   """Direct axis control through the /wmx/axes/* services."""

   import rclpy
   from rclpy.node import Node
   from wmx_r2_message.srv import SetAxes, StartAxesPose, StartAxesVelocity


   class DirectAxisControl(Node):
       def __init__(self):
           super().__init__('direct_axis_control')
           self._pos = self.create_client(StartAxesPose, '/wmx/axes/start_pos')
           self._mov = self.create_client(StartAxesPose, '/wmx/axes/start_mov')
           self._vel = self.create_client(StartAxesVelocity, '/wmx/axes/start_vel')
           self._stop = self.create_client(SetAxes, '/wmx/axes/stop')

           for client in (self._pos, self._mov, self._vel, self._stop):
               if not client.wait_for_service(timeout_sec=10.0):
                   raise RuntimeError(
                       f'{client.srv_name} not available. '
                       'Is wmx_core_motion_node active?'
                   )

       def _call(self, client, request):
           future = client.call_async(request)
           rclpy.spin_until_future_complete(self, future)
           response = future.result()
           if not response.success:
               self.get_logger().error(
                   f'{client.srv_name} refused: {response.message}'
               )
           return response.success

       def move_absolute(self, axes, targets, vel=0.1, acc=0.5, dec=0.5):
           """Move to an absolute target, in axis user units."""
           req = StartAxesPose.Request()
           req.axis = axes
           req.target = targets
           req.velocity = [vel] * len(axes)
           req.acc = [acc] * len(axes)
           req.dec = [dec] * len(axes)
           return self._call(self._pos, req)

       def move_relative(self, axes, displacements, vel=0.1, acc=0.5, dec=0.5):
           """Move by a displacement from wherever the axes are now."""
           req = StartAxesPose.Request()
           req.axis = axes
           req.target = displacements
           req.velocity = [vel] * len(axes)
           req.acc = [acc] * len(axes)
           req.dec = [dec] * len(axes)
           return self._call(self._mov, req)

       def move_velocity(self, axes, velocities, acc=0.5, dec=0.5):
           """Run at constant velocity until stopped. Sign selects direction."""
           req = StartAxesVelocity.Request()
           req.axis = axes
           req.velocity = velocities
           req.acc = [acc] * len(axes)
           req.dec = [dec] * len(axes)
           return self._call(self._vel, req)

       def stop(self, axes):
           """Decelerate to a stop. Never blocked by a controller."""
           req = SetAxes.Request()
           req.axis = axes
           req.data = [0] * len(axes)
           return self._call(self._stop, req)


   def main():
       rclpy.init()
       ctrl = DirectAxisControl()

       # +0.1 user units on axis 0 (0.1 rad with a radian parameter file).
       # The call returns as soon as the move starts, not when it ends.
       ctrl.move_relative([0], [0.1])

       ctrl.destroy_node()
       rclpy.shutdown()


   if __name__ == '__main__':
       main()

Taking the axes from a controller
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

If these calls return ``success: false`` with a message about a controller,
a motion controller is active and owns the axes. Deactivate **every** controller
listed in ``motion_controllers``. The arm configs list two:

.. code-block:: bash

   wros ros2 service call /wmx/lifecycle/set_node_state wmx_r2_message/srv/SetNodeState \
     '"{node_name: joint_trajectory_controller, transition: deactivate}"'
   wros ros2 service call /wmx/lifecycle/set_node_state wmx_r2_message/srv/SetNodeState \
     '"{node_name: joint_position_controller, transition: deactivate}"'

Send the same calls with ``transition: activate`` to give the axes back.

.. warning::

   Do **not** deactivate ``joint_state_broadcaster`` to free the axes. It
   switches the servos **off** when it deactivates, which drops an arm's
   holding torque. Deactivate the motion controller instead.

.. important::

   Direct axis commands require the axes to be initialized first: servo
   enabled, command mode set, and homed. The manipulator launch does this
   through ``joint_state_broadcaster``; from the general nodes alone, run the
   startup sequence in :doc:`../api_reference/ros2_services` first.

.. warning::

   These service calls cause **immediate physical motion** and bypass MoveIt2
   collision checking.

Adapting for Different Robots
-------------------------------------

WMX R2 is robot-agnostic by construction: no robot is baked into any launch
file. Supporting a new EtherCAT manipulator is a change to the four kinds of
configuration file listed in :doc:`../try_your_robot/robot_parameters` — the
ENI, the WMX parameter XML, the URDF/xacro, and the ROS 2 parameter YAML —
passed to the existing launch files as arguments. No source changes, and no
new launch file.

Configuration files to create or modify
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - File
     - Changes Required
   * - **ENI file**
     - Generate it from a scan of your bus with NetConfigurator, so the master
       knows which slaves are on the network, and keep it in ``/etc/eni``. See
       :doc:`../try_your_robot/wmx_web_tools`.
   * - **WMX XML parameters** (e.g., ``new_robot_wmx_parameters.xml``)
     - Define gear ratios, axis polarities, encoder modes, homing parameters,
       and limit switch settings for each servo axis
   * - **URDF / xacro** (and the SRDF, if using MoveIt 2)
     - Link geometry, joint axes and origins, and the planning limits. The
       joint names here must match the ``joint_name`` list in the YAML.
   * - **ROS2 YAML config** (e.g., ``new_robot_config.yaml``)
     - Set ``joint_axes``, ``joint_name`` list, ``joint_feedback_rate``,
       gripper values, and topic names

Steps to adapt
^^^^^^^^^^^^^^^

1. **Describe the network** -- Check that a matching ESI file is present in
   ``/opt/wmx3/ESI/`` for each servo drive; the drive manufacturer supplies it
   and NetConfigurator registers it. Then scan the bus, generate the ENI
   file, and make sure it is in ``/etc/eni``. See :doc:`../try_your_robot/wmx_web_tools`.

2. **Create the WMX parameter file** -- Copy ``cr3a_wmx_parameters.xml`` and
   modify gear ratios, polarities, and encoder settings for your servo drives.
   The gear ratio maps encoder counts to radians:

   .. code-block:: text

      numerator   = encoder counts per motor revolution x gear ratio
      denominator = 2 * pi (6.28319)

   .. warning::

      The numerator counts one revolution of the **joint output**, not of the
      motor, so the reducer ratio belongs in it. Omitting a 101:1 reducer
      makes every commanded distance wrong by that factor. See
      :doc:`../try_your_robot/robot_parameters` for the derivation and the
      shipped values.

3. **Create the YAML config** -- Copy ``example/cr3a_manipulator_config.yaml``
   and update. ``joint_axes`` and ``joint_name`` must be the **same lists, in
   the same order**, in all three motion nodes:

   .. code-block:: yaml

      joint_state_broadcaster:
        ros__parameters:
          joint_axes: [0, 1, 2, 3, 4, 5]   # WMX axis indices
          joint_feedback_rate: 100         # Hz
          joint_name: ["joint1", "joint2", "joint3",
                       "joint4", "joint5", "joint6"]
          encoder_joint_topic: /joint_states

      joint_trajectory_controller:
        ros__parameters:
          joint_axes: [0, 1, 2, 3, 4, 5]
          joint_name: ["joint1", "joint2", "joint3",
                       "joint4", "joint5", "joint6"]
          joint_trajectory_action: /my_robot_arm_controller/follow_joint_trajectory

      joint_position_controller:           # MoveIt Servo stream
        ros__parameters:
          joint_axes: [0, 1, 2, 3, 4, 5]
          joint_name: ["joint1", "joint2", "joint3",
                       "joint4", "joint5", "joint6"]
          joint_position_topic: /my_robot_arm_controller/joint_trajectory
          max_velocity: [0.5, 0.5, 0.5, 0.5, 0.5, 0.5]       # rad/s
          max_acceleration: [0.5, 0.5, 0.5, 0.5, 0.5, 0.5]   # rad/s^2

      wmx_core_motion_node:
        ros__parameters:
          motion_controllers:              # these own the axes while active
            - joint_trajectory_controller
            - joint_position_controller

      wmx_lifecycle_manager_node:
        ros__parameters:
          managed_nodes:                   # device-level nodes first
            - wmx_core_motion_node
            - wmx_io_node
            - wmx_ethercat_node
            - joint_state_broadcaster
            - joint_trajectory_controller
            - joint_position_controller

   This shows the keys to change, not the whole file; keep the other keys from
   the file you copied. If your robot has no gripper, remove the ``gripper_*``
   keys and ``gripper_controller``. The ``cr5a``, ``ovr6048k1-v`` and
   ``nachi_mz07`` configs are examples without a gripper.

   The XML path is **not** set in this YAML — it is passed to the launch file
   as ``wmx_param_file``, which injects it into the engine node as
   ``wmx_param_file_path``.

4. **Launch it** -- No new launch file. Pass your files as arguments:

   .. code-block:: bash

      wros ros2 launch wmx_r2_package wmx_r2_manipulator.launch.py \
          use_sim_time:=false \
          config_file:=/abs/path/to/new_robot_config.yaml \
          wmx_param_file:=/abs/path/to/new_robot_wmx_parameters.xml

5. **Update URDF/SRDF** (if using MoveIt2) -- Create a MoveIt2 configuration
   package for your robot with the correct kinematics, joint limits, and
   collision geometry. ``joint_trajectory_action`` must match the controller
   name in the MoveIt2 controllers YAML, and ``joint_position_topic`` must match
   ``command_out_topic`` in the MoveIt Servo YAML.

6. **Commission it** -- Verify the parameters, then run the low-speed
   single-axis procedure before any coordinated motion. See
   :doc:`../try_your_robot/index`.

What stays the same
^^^^^^^^^^^^^^^^^^^^

- Every node executable and every launch file — the robot is data, not code
- All service and topic names
- The ``FollowJointTrajectory`` action interface
- The ``wmx_r2_message`` custom interface types
- The build process

See :doc:`../api_reference/wmx_r2_package` for node and parameter details
and :doc:`../api_reference/wmx_r2_message` for the custom interface types.
