Natural-Language and Vision Control (VLM / LLM)
===============================================

`Movensys Intelligence <https://github.com/movensys/movensys-intelligence>`_
is an application layer on top of WMX R2 that lets a robot be driven by
natural language and vision. A vision-language model (VLM) and large language
model (LLM) interpret camera images and spoken or typed instructions, then
issue motion commands to the robot through a FastAPI service that bridges to
the WMX R2 / MoveIt2 stack.

Unlike the other entries in this section, this is **not** a motion-planning
backend. It runs above a planning backend (MoveIt2) and calls the
``/wmx/moveit2/*`` services to move the arm.

Architecture
------------

.. mermaid::
   :caption: Movensys Intelligence — perception and language to motion
   :zoom:

   flowchart LR
       USER["Voice / text<br/>instruction"]
       WHISPER["Whisper STT"]
       VLM["VLM / LLM<br/>(vLLM, OpenAI API)"]
       MEM["Memory<br/>(Qdrant vector DB)"]
       API["FastAPI service<br/>Movensys Manipulator API"]
       BRIDGE["ROS2 bridge node"]
       WMX["WMX R2 / MoveIt2"]
       ROBOT["Robot + cameras"]
       YOLO["YOLO detectors"]

       USER --> WHISPER --> API
       USER --> API
       API --> VLM
       VLM <--> MEM
       VLM --> API
       API --> BRIDGE --> WMX --> ROBOT
       ROBOT --> YOLO --> BRIDGE
       BRIDGE --> API

The flow is: a spoken instruction is transcribed by **Whisper**, or text is
sent directly. The **VLM/LLM** receives the instruction together with the
latest camera images and any relevant context retrieved from the **memory**
store, and produces a motion command. The **FastAPI** service forwards that
command through its **ROS2 bridge** to the WMX R2 / MoveIt2 services, which
execute the motion on the robot. Perception nodes (**YOLO** detectors) publish
detected object poses back through the bridge.

Components
----------

.. list-table::
   :header-rows: 1
   :widths: 28 72

   * - Component
     - Role
   * - **FastAPI service** (``movensys_vlm/main.py``)
     - "Movensys Manipulator API" — hosts the REST + WebSocket API, web UI,
       and the ROS2 bridge node
   * - **vLLM**
     - Serves the VLM/LLM behind an OpenAI-compatible endpoint
       (``VLM_BASE_URL``, default ``http://localhost:9000/v1``;
       ``VLM_MODEL_NAME`` selects the model)
   * - **Whisper**
     - Speech-to-text for voice instructions
       (``POST /api/whisper/transcribe``)
   * - **Qdrant vector DB**
     - Long-term memory / retrieval for the language model
       (``MEMORY_*`` settings)
   * - **Embedding server** (TEI)
     - Turns text into vectors for the memory. Starts together with Qdrant
   * - **Arize Phoenix** (optional)
     - Tracing and observability for model calls (``PHOENIX_*`` settings)
   * - **ROS2 bridge** (``movensys_vlm/ros2_node.py``)
     - Subscribes to robot state, camera, and perception topics and calls the
       WMX R2 / MoveIt2 motion services

Connection to WMX R2
----------------------

The ROS2 bridge node talks to the WMX R2 / MoveIt2 stack through these
interfaces:

.. list-table::
   :header-rows: 1
   :widths: 45 25 30

   * - Interface
     - Direction
     - Purpose
   * - ``/wmx/moveit2/get_eef_pose``
     - service client
     - Read the current end-effector pose
   * - ``/wmx/moveit2/absolute_base_eef_cartesian``
     - service client
     - Move to an absolute Cartesian pose (base frame)
   * - ``/wmx/moveit2/relative_base_eef_cartesian``
     - service client
     - Move by a relative Cartesian offset (base frame)
   * - ``/wmx/moveit2/relative_tool_eef_cartesian``
     - service client
     - Move by a relative Cartesian offset (tool frame)
   * - ``/wmx/moveit2/{absolute_base_eef_joint_movement, joint_movement, relative_joint_movement}``
     - service client
     - Joint-space moves
   * - ``/wmx/set_gripper``
     - service client
     - Open/close the gripper (``std_srvs/srv/SetBool``)
   * - ``/joint_states``
     - subscribe
     - Joint feedback for the live UI
   * - ``/image_top/*`` and ``/image_hand/*``
     - subscribe
     - RGB, depth, and camera info for the VLM and UI
   * - ``/wmx/moveit2/eef_pose``, ``/wmx/moveit2/eef_rpy``
     - subscribe
     - Live end-effector pose for the UI
   * - ``/board``, ``/piece_1``, ``/piece_2``, ``/dice``
     - subscribe
     - Object poses (``geometry_msgs/Pose``)
   * - ``/yolo_dice_detector/dice_number``
     - subscribe
     - Number on the dice (``std_msgs/Int32``)
   * - ``/yolo_dice_detector/debug_image``, ``/yolo_cube_detector/debug_image``
     - subscribe
     - Detector debug images for the UI

The custom service types (``GetEefPose``, ``MovePose``, ``MoveJoints``) come
from the ``movensys_manipulator_moveit_config`` package.

API Surface
-----------

The FastAPI service exposes (among others):

- **Language** — ``POST /api/vlm/infer``, ``GET /api/vlm/system_prompt``,
  ``GET /api/vlm/memory``, ``POST /api/whisper/transcribe``
- **Motion** — ``POST /api/move/absolute_cartesian_base``,
  ``/api/move/relative_cartesian_base``, ``/api/move/relative_cartesian_tool``,
  ``/api/move/absolute_joint_pose``, ``/api/move/joint_absolute``,
  ``/api/move/joint_relative``,
  ``POST /api/services/gripper``
- **State streams** — WebSocket endpoints under ``/api/stream/*`` for
  end-effector pose, joint states, and camera feeds
- **Web UI** — ``/cameras`` and ``/vlm`` pages, with OpenAPI docs at ``/docs``

Running It
----------

Movensys Intelligence runs as a set of Docker Compose services.

.. list-table:: Services and ports
   :header-rows: 1
   :widths: 26 12 62

   * - Service
     - Port
     - Purpose
   * - ``movensys_vlm``
     - 8000
     - FastAPI REST/WebSocket API and the ROS2 bridge
   * - ``vllm``
     - 9000
     - OpenAI-compatible inference server
   * - ``whisper``
     - 9010
     - Speech-to-text
   * - ``vectordb`` (Qdrant)
     - 6333
     - Long-term vector memory
   * - ``embed`` (TEI)
     - 9020
     - Text embeddings for the vector memory
   * - ``movensys_robopoly``
     - 7999
     - The Robopoly sample application
   * - ``phoenix`` (optional)
     - 6006
     - LLM trace UI

.. note::

   Each service downloads its model from Hugging Face into
   ``movensys_vlm/models/`` on the first start, so the first start needs
   internet access and takes longer. Later starts reuse the files. The models
   are set in ``movensys_vlm/docker/.env``: Gemma 4 E4B for the VLM, Whisper
   large-v3 (large-v3-turbo in OpenVINO format on Intel), and
   multilingual-e5-small for the embeddings.

The ROS 2 bridge must use the same ``ROS_DISTRO``, ``ROS_DOMAIN_ID`` and
``RMW_IMPLEMENTATION`` as WMX R2 and the manipulator container. It also builds
its service types from ``movensys-manipulator``, so clone that repository to
``~/workspaces/movensys_ws/src/movensys-manipulator`` first.

Set the accelerator and architecture, then start the services:

.. code-block:: bash

   export XPU_CORE=nvidia-gpu        # {nvidia-gpu, intel-xpu}
   export CPU_ARCH=x86-64            # {x86-64, arm64}

   cd ~/workspaces/movensys-intelligence/movensys_vlm/docker

   # 1. Serve the VLM/LLM with vLLM (not on Intel Panther Lake, see below)
   COMPOSE_PROFILES=$XPU_CORE docker compose -f vllm.yaml up -d --build

   # 2. Vector-DB memory and embeddings (profile is CPU_ARCH, not XPU_CORE)
   COMPOSE_PROFILES=$CPU_ARCH docker compose -f vectordb.yaml up -d --build

   # 3. Speech-to-text
   COMPOSE_PROFILES=$XPU_CORE docker compose -f whisper.yaml up -d --build

   # 4. The FastAPI service and ROS2 bridge
   COMPOSE_PROFILES=$XPU_CORE docker compose -f movensys_vlm.yaml up -d --build

On Intel Panther Lake, vLLM does not run in Docker. Replace step 1 with these
scripts, which build and run vLLM on the host. The other steps are the same:

.. code-block:: bash

   cd ~/workspaces/movensys-intelligence/movensys_vlm/docker
   ./vllm-intel-build.sh     # once
   ./vllm-intel-run.sh       # keeps running in this terminal

Wait until vLLM logs ``application startup complete`` before sending requests.
A pick-and-place example is included in the repository. **It moves the arm**, and
its positions are for the CR3A Robopoly setup:

.. code-block:: bash

   cd ~/workspaces/movensys-intelligence
   python3 movensys_sample/movensys_robopoly/pick_and_place.py red_cube GO true

.. note::

   The Movensys Intelligence services connect to a running WMX R2 /
   MoveIt2 session. Bring up the robot (or simulation) first — see
   :doc:`moveit2_integration` and
   :doc:`../getting_started/install_wmx3`.

Supported accelerators include NVIDIA desktop GPUs and Jetson Thor
(``nvidia-gpu``) and Intel B60 / Panther Lake (``intel-xpu``).

.. tip::

   On Jetson Thor or Intel Panther Lake, drop kernel caches between restarts
   if memory pressure builds up: ``sync && sudo sysctl vm.drop_caches=3``

The full bring-up, teardown, and Phoenix-tracing options are in
``movensys_vlm/doc/running.md``. See :doc:`../examples/robopoly_game` for the
sample application end to end.
