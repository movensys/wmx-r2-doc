Release Notes
=============

Release 0.4
-----------

This release adds two robots, makes MoveIt Servo motion smoother, and adds
faster EtherCAT network drivers. Use the same release of ``wmx-r2``,
``movensys-manipulator`` and ``movensys-simulation`` together.

New features
^^^^^^^^^^^^

- **Two new robots (experimental):** Oriental Motor OVR6048K1-V and Nachi
  MZ07LF, with MoveIt2, Robot Option, ``ros2_control`` and Isaac Sim files. See
  :doc:`try_your_robot/validated_hardware`.
- **Smoother MoveIt Servo:** ``joint_position_controller`` now streams into a
  WMX3 cyclic buffer, with speed and acceleration limits per joint. See
  :ref:`joint_position_controller <joint-position-controller>`.
- **Safer switching between planned and Servo motion:** a planned goal ends the
  Servo stream and waits until all axes are idle. A new goal is rejected while
  another one is running. See :ref:`controller-arbitration`.
- **Smoother keyboard jogging:** in POSE mode the target moves with limited
  speed and acceleration. See :doc:`try_your_robot/first_motion`.
- **More EtherCAT drivers:** setup steps for AF_XDP, DPDK and the dedicated
  ``rt_*.ko`` drivers. See :doc:`getting_started/install_wmx_runtime`.

Fixes
^^^^^

- WMX error messages now match the error code.
- The ``wmx-r2`` container can read the ENI files in ``/etc/eni``.
- The CR3A gripper model has the correct mesh and position.

What to update
^^^^^^^^^^^^^^

.. list-table::
   :header-rows: 1
   :widths: 34 66

   * - Item
     - What to do
   * - ``joint_position_controller`` config
     - Rename ``joint_trajectory_topic`` to ``joint_position_topic``. Remove
       ``accel_ratio``, ``default_velocity`` and ``min_step``. Set
       ``max_velocity`` and ``max_acceleration`` for your robot.
   * - ``servo.yaml``
     - Set ``publish_joint_velocities: true``, and use the same
       ``publish_period`` as ``joint_position_controller``.
   * - Servo speed
     - CR3A and CR5A now jog slower: ``scale.linear`` is 0.175 (was 0.4) and
       ``scale.rotational`` is 0.306 (was 0.8).
   * - CR3A gripper
     - The gripper position in the robot model changed. Check your saved poses
       and pick-and-place positions.
   * - Engine start
     - Communication starts 5 seconds later by default. Change it with
       ``communication_start_delay_sec``.
   * - Docker
     - Rebuild the images. On x86-64, ``/dev/hugepages`` must exist on the
       host. On arm64, the ``wmx-r2`` container no longer uses the NVIDIA
       runtime.

Known issues
^^^^^^^^^^^^

- **OVR6048K1-V and Nachi MZ07LF:** the shipped ``wmx-r2`` configs still use the
  old ``joint_position_controller`` keys, so MoveIt Servo does not move these
  arms. Planned motion is not affected. See :doc:`api_reference/wmx_r2_package`.
- **OVR6048K1-V:** the shipped ``servo.yaml`` does not send joint velocities and
  has the old, higher speed scale. See :doc:`try_your_robot/first_motion`.
- **Humble:** the AF_XDP and DPDK drivers do not work in the Humble container,
  because Ubuntu 22.04 does not have the libraries they need. Use ``sock_raw``
  or a dedicated ``rt_*.ko`` driver. See
  :ref:`the driver table <nic-driver-ros-distro>`.
