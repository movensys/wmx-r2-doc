Troubleshooting
===============

.. warning::

   Several symptoms below are caused by wrong robot parameters, and the fix is
   to correct the parameter — not to compensate for it elsewhere. Scaling a
   URDF to hide a wrong gear ratio, or flipping a sign in application code to
   hide a wrong polarity, leaves the robot able to move unexpectedly in every
   path that does not go through your workaround. See
   :doc:`../try_your_robot/robot_parameters`.

Robot Moves in the Wrong Direction
-----------------------------------

**Symptom:** A positive command moves the joint in the negative direction, or
RViz and the physical robot move opposite ways.

**Solutions:**

- Read back the polarity the engine actually holds:

  .. code-block:: bash

     wros ros2 service call /wmx/engine/get_axis_param wmx_r2_message/srv/GetAxisParam \
       '"{axis: [0,1,2,3,4,5]}"'

- Correct ``AxisPolarity`` for that axis in the robot's WMX parameter XML
  (``+1`` or ``-1``) and rebuild, or override it for testing:

  .. code-block:: bash

     wros ros2 service call /wmx/axes/set_axis_polarity wmx_r2_message/srv/SetAxes \
       '"{axis: [0], data: [-1]}"'

- Confirm the URDF's sign convention for that joint (``<axis xyz>`` together
  with the joint ``<origin rpy>``) before deciding which sign is correct.
- Re-verify with the single-axis procedure in
  :doc:`../try_your_robot/first_motion`. A runtime polarity override is lost on
  the next engine restart — write the corrected value into the XML.

Robot Moves the Wrong Distance
-------------------------------

**Symptom:** A commanded 90° rotation produces a visibly different physical
rotation, or the robot moves by a large factor more or less than expected.

**Solutions:**

- Check ``AxisGearRatioNumerator`` and ``AxisGearRatioDenominator`` against the
  drive's encoder resolution and the joint's reducer ratio:
  ``numerator = encoder counts per motor revolution × gear ratio``.
- Confirm ``AxisGearRatioDenominator`` is 2π. Any other value changes the unit
  of every position, velocity, and acceleration in the ROS 2 interface.
- Verify against the running engine with ``/wmx/engine/get_axis_param``, not against the
  file — the engine may be holding values from a previous session, since the
  general nodes load no parameter file.
- Re-measure with a small commanded step and a physical reference; see
  :doc:`../try_your_robot/first_motion`.

Wrong Joint Moves
-----------------

**Symptom:** Commanding ``joint2`` moves a different physical joint.

**Solutions:**

- Compare ``joint_name`` and ``joint_axes`` in the robot's application YAML.
  They are matched by position: ``joint_name[i]`` is driven by
  ``joint_axes[i]``.
- Confirm the EtherCAT chain order, which is what assigns the axis indices:

  .. code-block:: bash

     wros ros2 service call /wmx/ecat/get_master_info \
       wmx_r2_message/srv/EcatGetMasterInfo '"{master_id: 0}"'

- Re-cabling the drives in a different order shifts every axis index after the
  change, with no error anywhere in ROS 2.

All Joints Offset by a Constant
--------------------------------

**Symptom:** The robot's poses are consistently shifted from the URDF zero, in
the same direction, by roughly the same amount per joint.

**Solutions:**

- Check ``AbsoluteEncoderHomeOffset`` (and ``HomePosition``) for each axis. The
  shipped files use ``0.0``, which asserts that the drive's absolute zero is
  the URDF zero — a per-unit property, not a per-model one.
- Move each joint to a known mechanical reference and compare ``actual_pos``
  against the value the URDF zero implies.

No /wmx Services or Topics at All
---------------------------------

**Symptom:** ``ros2 service list | grep /wmx`` shows only
``/wmx/engine/*`` and ``/wmx/lifecycle/*``. No ``/wmx/axes/``,
``/wmx/io/``, or ``/wmx/ecat/``. ``/joint_states`` is silent.

This is the most common "nothing works" report, and it is usually not a
crash.

**Cause:** ``wmx_core_motion_node``, ``wmx_io_node``, ``wmx_ethercat_node``,
and every controller are managed (lifecycle) nodes. They advertise their
interfaces only while they are ``active``, and
``wmx_lifecycle_manager_node`` activates them only once the engine reports
``Communicating``.

**Solutions:**

- Read the actual node states first:

  .. code-block:: bash

     wros ros2 service call /wmx/lifecycle/get_node_states \
       wmx_r2_message/srv/GetNodeStates

- If they are ``unconfigured``, the engine is not communicating. Fix that
  first:

  .. code-block:: bash

     wros ros2 service call /wmx/engine/get_engine_status std_srvs/srv/Trigger

- If the engine *is* communicating and the nodes are still down, bring them
  up by hand and read the error the failed transition logs:

  .. code-block:: bash

     wros ros2 service call /wmx/lifecycle/set_node_state \
       wmx_r2_message/srv/SetNodeState \
       '"{node_name: \"\", transition: bringup}"'

- A node missing from the list entirely was never started — check the launch
  file and the ``managed_nodes`` list in the config YAML.

Motion Service Answers success: false
-------------------------------------

**Symptom:** ``/wmx/axes/start_pos``, ``start_mov``, ``start_vel``,
``start_jog``, or ``start_home`` returns ``success: false`` with a message
about a controller.

**Cause:** A node listed in ``motion_controllers`` — the trajectory,
position, or differential controller — is ``active`` and owns the axes.
``wmx_core_motion_node`` blocks manual motion so a jog cannot fight a
running trajectory.

A name that is listed but **never launched** counts as active too. If you
run ``wmx_r2_general_nodes.launch.py`` with a config that still lists the
three controllers, every motion call answers ``a controller is active and
owns the axes`` although no controller is running. The shipped
``wmx_r2_general_nodes_config.yaml`` sets ``motion_controllers: ['']`` for
this reason; update a copied config the same way.

**Solutions:**

- ``/wmx/axes/stop`` is never blocked; use it to stop the machine.
- To take manual control, deactivate the controller:

  .. code-block:: bash

     wros ros2 service call /wmx/lifecycle/set_node_state \
       wmx_r2_message/srv/SetNodeState \
       '"{node_name: joint_trajectory_controller, transition: deactivate}"'

- Note that deactivating ``joint_state_broadcaster`` switches the **servos
  off**, which drops an arm's holding torque. Deactivate the motion
  controller, not the broadcaster.

Parameter Change Has No Effect
------------------------------

**Symptom:** ``ros2 param set`` succeeds but nothing changes.

**Cause:** Every WMX R2 node reads its parameters **once at construction**.
There is no parameter-set callback; rclcpp accepts the change and the node
ignores it.

**Solution:** Edit the config YAML and restart the node.

Device Creation Failures
------------------------

**Symptom:** ``Failed to create device after N attempts``

**Solutions:**

- Verify the WMX Runtime is installed: ``ls /opt/wmx3/lib/libwmx3api.a``
- Ensure you are running with ``sudo``
- Check that no other WMX application is running (lock contention causes
  error code 297)
- If the error persists after stopping other applications, reboot to clear
  stale device locks

EtherCAT Scan Failures
-----------------------

**Symptom:** ``Failed to scan network``

**Solutions:**

- Verify the EtherCAT cable is connected to the correct dedicated Ethernet
  port
- Ensure all servo drives are powered on
- Check that ``/opt/wmx3/ESI/`` holds a matching EtherCAT Slave Information
  (ESI) file for each servo drive on the chain
- Check that ``/etc/eni/`` holds the EtherCAT Network Information (ENI) file
  for each device type on the chain; the engine reads ENI files from no other
  folder
- Verify the EtherCAT Ethernet port does **not** have an IP address assigned

Communication Start Failures
-----------------------------

**Symptom:** ``Failed to start communication``

**Solutions:**

- Check that the EtherCAT network scan succeeded (look for earlier scan
  errors in the log)
- Verify servo drives are properly daisy-chained (IN port to OUT port)
- Remove any IP address from the EtherCAT network interface
- With ``ndd_af_xdp.so`` or ``ndd_dpdk.so``, check that the container has the
  libraries the driver needs. The command must print nothing:

  .. code-block:: bash

     wros ldd /opt/wmx3/platform/ethercat/ndd_dpdk.so '|' grep '"not found"'

  Missing libraries mean a Humble image, or a Jazzy image that is too old and
  must be rebuilt. See :ref:`the driver table <nic-driver-ros-distro>`.
- With the DPDK driver, keep ``communication_start_delay_sec`` on
  ``wmx_engine_node`` at its default of 5 seconds, or raise it. A normal start
  therefore takes a few seconds before the state becomes ``Communicating``
- Check the WMX engine status:

  .. code-block:: bash

     wros ros2 service call /wmx/engine/get_engine_status std_srvs/srv/Trigger

Joint States All Zero
---------------------

**Symptom:** ``/joint_states`` publishes but all position values are zero.

**Solutions:**

- Verify engine is in ``Communicating`` state (see above)
- Check that servo drives are enabled (no amplifier alarms):

  .. code-block:: bash

     wros ros2 topic echo /wmx/axes/status --field amp_alarm

- Verify the ``wmx_param_file`` launch argument points to the correct WMX
  parameter XML for your robot (the launch file injects it into the engine
  node as ``wmx_param_file_path``)
- Clear alarms and re-enable servos:

  .. code-block:: bash

     wros ros2 service call /wmx/axes/clear_amp_alarm wmx_r2_message/srv/SetAxes \
       '"{axis: [0,1,2,3,4,5]}"'

Servo Alarm Errors
------------------

**Symptom:** Servo drives report amplifier alarms; motion commands are
rejected.

**Solutions:**

- Clear alarms via the service:

  .. code-block:: bash

     wros ros2 service call /wmx/axes/clear_amp_alarm wmx_r2_message/srv/SetAxes \
       '"{axis: [0,1,2,3,4,5]}"'

- Check for physical obstructions or overcurrent conditions on the robot
- Verify gear ratios and polarities match the physical servo configuration
  (see :doc:`../try_your_robot/robot_parameters`). A wrong polarity drives the
  joint away from its target, which shows up as a following error or an
  overcurrent alarm rather than as an obviously wrong direction.

Trajectory Execution Failures
------------------------------

**Symptom:** A ``FollowJointTrajectory`` goal is rejected or aborted.

**Rejected before any motion:**

- The node is not ``active`` — see *No /wmx Services or Topics at All*.
- Another goal is already running. Only one at a time.
- ``joint_names`` in the goal does not map cleanly onto the ``joint_name``
  parameter: an unknown name, a repeated name, or a missing one. Compare the
  MoveIt2 controller configuration against the robot's YAML.

**Aborted during execution:**

- More than **1000** waypoints. The limit is compile-time; re-time or
  decimate the trajectory.
- ``error_code`` set to a raw WMX code — read the message in the log for the
  WMX error description.
- ``GOAL_TOLERANCE_VIOLATED`` means the motion did not finish within 10 s
  after its planned duration. Usually a servo that cannot keep up, an axis
  still alarmed, or a gear ratio that makes the commanded distance far larger
  than intended.

**Also check:**

- All servos are enabled and free of alarms (``/wmx/axes/status``).
- The action name matches on both sides: ``joint_trajectory_action`` in the
  robot YAML and the controller name in the MoveIt2 controllers YAML.


MoveIt Servo Keeps Waiting for Robot State
------------------------------------------

**Symptom:** ``servo_node`` prints ``Waiting to receive robot state update.``
once a second, forever, although ``/joint_states`` is publishing.

**Checks, in order:**

1. **Every URDF joint is in** ``/joint_states``. The CR3A model has eight
   moving joints, ``joint1``–``joint6`` plus ``picker_1_joint`` and
   ``picker_2_joint``; MoveIt does not consider the state complete with six.

   .. code-block:: bash

      mros ros2 topic echo --once /joint_states --field name

   ``joint_state_broadcaster`` always appends ``gripper_joint_name``, so the
   picker joints are missing only when the robot config does not list them
   (the robot option config has no gripper).

2. **The clocks agree.** With ``use_sim_time:=true`` on both stacks, the
   stamps on ``/joint_states`` must track ``/clock``; Isaac Sim must be
   playing.

   .. code-block:: bash

      mros ros2 topic echo --once /clock --field clock.sec
      mros ros2 topic echo --once /joint_states --field header.stamp.sec

3. **The arm is not perfectly still.** In ``moveit_servo`` 2.12.4 (the Jazzy
   binary), Servo starts only after the planning scene receives a joint state
   newer than Servo's own start time, and the scene is refreshed from
   ``/joint_states`` **only when a joint value changes**. An arm that is
   completely still — every position and velocity identical in every
   message, which is normal for a homed axis in simulation — never refreshes
   it, and Servo waits forever. Restarting does not help.

   **Workaround:** move any joint slightly after Servo starts — a small plan
   and execute in RViz, or a jog. Servo continues within a second and stays
   running. Upstream MoveIt has fixed the start-up check on ``main``; a Jazzy
   release with the fix removes the need for this.

MoveIt Servo Runs but the Robot Does Not Move
---------------------------------------------

**Symptom:** ``servo_node`` publishes on
``/movensys_manipulator_arm_controller/joint_trajectory``, but the arm stays
still. No error is shown. Planned motion works.

**Solutions:**

- Check which topic the controller reads:

  .. code-block:: bash

     wros ros2 param get /joint_position_controller joint_position_topic

  If it answers ``/joint_position_topic/no_param``, the robot YAML still uses
  the old key ``joint_trajectory_topic``. Rename it to
  ``joint_position_topic`` and restart. See
  :ref:`joint_position_controller <joint-position-controller>`.
- Check that no planned goal is running. Servo commands are dropped while a
  goal runs.

Container Does Not Start or Build
---------------------------------

**Symptom:** ``docker compose up`` or ``docker compose build`` fails for
``wmx_r2_container``.

**Solutions:**

- An error about ``/dev/hugepages`` on x86-64 means the folder is missing on
  the host. Mount it, then start the container again:

  .. code-block:: bash

     sudo mkdir -p /dev/hugepages
     sudo mount -t hugetlbfs nodev /dev/hugepages

- ``Unable to locate package librte-ethdev24`` on Humble means your ``wmx-r2``
  copy is too old. Update it: the packages are now installed only on Jazzy.

Gripper Not Responding
-----------------------

**Symptom:** Gripper open/close service calls succeed but the gripper
does not move.

**Solutions:**

- Verify the I/O module is part of the EtherCAT daisy chain
- Check EtherCAT communication is active (engine state = ``Communicating``)
- Test the I/O directly:

  .. code-block:: bash

     wros ros2 service call /wmx/set_gripper std_srvs/srv/SetBool '"{data: true}"'

- Check ``pre_setup_io``. It defaults to ``false``, and with it false the
  controller skips the gripper power-up sequence at ``configure`` — the
  service then toggles a bit on an unpowered gripper. The power-up addresses
  are compiled in, so set it ``true`` only if your gripper matches them.
- ``[pre_setup_io] gripper state unexpected: switchData=113, powerData=0``
  means the power byte (output byte 28) was written and read back correctly,
  but the gripper's power-ok input (input byte 0, bit 1) was still ``0``. The
  check reads that input in the same instant as the write, before the output
  has gone out on the bus and the gripper has powered up, so it is usually
  only a warning. Read the input again a moment later:

  .. code-block:: bash

     wros ros2 service call /wmx/io/get_in_bit wmx_r2_message/srv/GetIoBit \
       '"{addr: 0, bit: 1}"'

  ``data: 1`` means the gripper is fine. ``data: 0`` means it really has no
  power: check its 24 V supply and which input its power-ok signal is wired
  to.
- Confirm ``gripper_address: [byte, bit]`` matches the wiring, and drive the
  bit directly to isolate the controller:

  .. code-block:: bash

     wros ros2 service call /wmx/io/set_out_bit wmx_r2_message/srv/SetIoBit \
       '"{addr: 0, bit: 0, data: 1}"'

Nodes Not Found
---------------

**Symptom:** ``wros ros2 pkg list | grep wmx`` returns nothing.

**Solutions:**

- Check the container is running: ``docker ps | grep wmx_r2_container``. The
  packages live inside it, not on the host — ``wros`` sources the workspace
  for you, so there is nothing to source by hand.
- Rebuild if needed: ``wros colcon build``
- ``FileNotFoundError`` for a launch file that exists in ``src``: the
  repository was deleted and cloned again on the host while the container
  was running. The container still has the old, now-empty bind mount, so the
  symlinked install points at nothing. Restart the container
  (``docker restart wmx_r2_container``) so it mounts the new directory.
- Check the two-stage build was done correctly (message package first).
  See :doc:`../getting_started/index`.

Build Errors
------------

**Symptom:** Linker errors referencing ``coremotionapi``, ``wmx3api``, or
other WMX libraries.

**Solutions:**

- Verify the WMX Runtime and SDK are installed. The MIT-licensed ROS 2
  packages link against the proprietary WMX libraries and cannot be built
  without them (see :doc:`../licensing`): ``ls /opt/wmx3/lib/``
- Ensure ``LD_LIBRARY_PATH`` includes ``/opt/wmx3/lib/``:

  .. code-block:: bash

     export LD_LIBRARY_PATH=/opt/wmx3/lib:$LD_LIBRARY_PATH

- Install missing ROS2 dependencies:

  .. code-block:: bash

     cd ~/workspaces/movensys_ws
     rosdep install --from-paths src --ignore-src -y

Getting Help
------------

For additional support, contact your MOVENSYS representative or file an
issue on the project repository.
