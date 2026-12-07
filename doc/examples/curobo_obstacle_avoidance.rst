cuRoboV2 Obstacle Avoidance
===========================

The end effector moves to a target pose while a cuRoboV2 MPC keeps replanning
around obstacles seen by the depth camera, even ones that move during the
motion. The MPC output streams to the arm through WMX R2's
``dynamic_trajectory_controller``. See :doc:`../integration/curobo_integration`
for how it works and :doc:`examples` for the shared manipulator setup. All
commands run through ``mros``, in a container built from an Isaac ROS image
(cuRoboV2 is installed at ``/opt/curobo_v2``).

The scenario reuses the Nvblox obstacle-avoidance scenes.

.. tab-set::

   .. tab-item:: Simulation

      1. Open the Isaac Sim scene:
         ``~/workspaces/movensys-simulation/<MANIPULATOR_MODEL>/5a_obstacle_avoidance_simulation.usd``

      2. Run the simulator bridge. It follows the cuRobo trajectory itself, so
         no WMX R2 node is needed:

         .. code-block:: bash

            mros ros2 launch movensys_manipulator_moveit_config sim_bridge.launch.py use_sim_time:=true

      3. Launch cuRoboV2:

         .. code-block:: bash

            mros ros2 launch movensys_manipulator_isaac_ros_config isaac_curobo.launch.py use_sim_time:=true

         Wait for the cuRobo panel in RViz to leave "Waiting for
         curobo_node..." (about 1 min of warm-up).

      4. Move the arm from RViz: drag the goal marker, then **Plan & Execute**.
         Or send the scripted targets:

         .. code-block:: bash

            mros ros2 launch movensys_manipulator_isaac_ros_config curobo_eef_client.launch.py use_sim_time:=true

      5. (optional) Tune the camera transform:

         .. code-block:: bash

            mros ros2 launch movensys_manipulator_perception camera_transform_tuning.launch.py use_sim_time:=true \
                 parent_frame:=world_manipulator child_frame:=camera_nvblox_color_optical_frame

   .. tab-item:: HIL

      1. Open the Isaac Sim scene:
         ``~/workspaces/movensys-simulation/<MANIPULATOR_MODEL>/5b_obstacle_avoidance_hil.usd``

      2. Start WMX R2 for the manipulator (real WMX runtime) with
         ``use_sim_time:=true`` (see
         ``~/workspaces/movensys_ws/src/wmx-r2/doc/launch_manipulator.md``).
         ``dynamic_trajectory_controller`` must be active.

      3. Launch cuRoboV2:

         .. code-block:: bash

            mros ros2 launch movensys_manipulator_isaac_ros_config isaac_curobo.launch.py use_sim_time:=true

         Wait for the cuRobo panel in RViz to leave "Waiting for
         curobo_node..." (about 1 min of warm-up).

      4. Move the arm from RViz: drag the goal marker, then **Plan & Execute**.
         Or send the scripted targets:

         .. code-block:: bash

            mros ros2 launch movensys_manipulator_isaac_ros_config curobo_eef_client.launch.py use_sim_time:=true

      5. (optional) Tune the camera transform:

         .. code-block:: bash

            mros ros2 launch movensys_manipulator_perception camera_transform_tuning.launch.py use_sim_time:=true \
                 parent_frame:=world_manipulator child_frame:=camera_nvblox_color_optical_frame

   .. tab-item:: Real

      1. Open the Isaac Sim scene:
         ``~/workspaces/movensys-simulation/<MANIPULATOR_MODEL>/5c_obstacle_avoidance_real.usd``

      2. Start WMX R2 for the manipulator on the robot (see
         ``~/workspaces/movensys_ws/src/wmx-r2/doc/launch_manipulator.md``).
         ``dynamic_trajectory_controller`` must be active.

      3. Launch cuRoboV2:

         .. code-block:: bash

            mros ros2 launch movensys_manipulator_isaac_ros_config isaac_curobo.launch.py

         Wait for the cuRobo panel in RViz to leave "Waiting for
         curobo_node..." (about 1 min of warm-up).

      4. Move the arm from RViz: drag the goal marker, then **Plan & Execute**.
         Or send the scripted targets:

         .. code-block:: bash

            mros ros2 launch movensys_manipulator_isaac_ros_config curobo_eef_client.launch.py

      5. (optional) Tune the camera transform:

         .. code-block:: bash

            mros ros2 launch movensys_manipulator_perception camera_transform_tuning.launch.py \
                 parent_frame:=world_manipulator child_frame:=camera_nvblox_link
