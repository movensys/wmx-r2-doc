Install WMX Runtime
===================

What is WMX Motion Engine?
---------------------------

The WMX motion engine is MOVENSYS's software-defined motion control. It
replaces the dedicated hardware motion controller used in a conventional setup.
The engine runs directly on the PC and drives the servos over EtherCAT. It
handles both cyclic process data (PDO) and configuration data (SDO) on the bus.

.. figure:: /_static/images/one_pc.png
   :alt: WMX software motion running on a single PC and driving servos directly over EtherCAT
   :width: 100%

   With WMX there is no separate motion controller. The PC runs the software
   motion engine and talks to the servo drives directly over EtherCAT.

Running the motion on a single PC removes the separate controller box and the
cabling that connects it. This shrinks the overall footprint and lowers the
parts count and cost. It is also what makes One-Chip Physical AI possible: the
motion runs on the same chip as the AI that decides it. The motion runs in software on a real-time kernel instead of on fixed controller
hardware. WMX software motion drives up to 128 axes on a 31.25 µs to 1 ms cycle and keeps
deterministic real-time performance.

.. figure:: /_static/images/soft_motion.png
   :alt: Conventional hardware motion control versus WMX software motion, comparing axis count and cycle time
   :width: 100%

   Conventional hardware control handles up to 32 axes on a 250 µs to 1 ms cycle.
   WMX software motion drives up to 128 axes on a 31.25 µs to 1 ms cycle depending the hardware.

The engine is built on MOVENSYS's proprietary Soft Motion technology and holds
the highest EtherCAT master. It exposes more than 200
APIs for trajectory conversion, EtherCAT and fieldbus communication, digital and
analog I/O, and engine control. Users can build applications in C, C++, C#, or
Python. This is the same engine that WMX R2 drives underneath the ROS2 layer.

WMX has been proven over 25 years in demanding industrial fields such as
semiconductor and precision robotics. The runtime is free to evaluate in renewable 
6-hour sessions that you extend by restarting the engine. A commercial license removes the time
limit for production use.

With the real-time kernel in place (see :doc:`computer_setup`), install the WMX
runtime, isolate the CPU cores for the real-time threads, and point the runtime
at the EtherCAT NIC.

1. Install the WMX runtime
--------------------------

.. tab-set::

   .. tab-item:: x86-64
      :sync: x86

      **Download WMX3** from the terminal:

      .. code-block:: bash

         sudo apt install -y wget unzip
         wget -N https://github.com/movensys/wmx-r2-doc/releases/download/wmx3-release-0.4/20261222_WMX3_v3.7_Linux_x86.zip

      **Install WMX3** — extract the archive and run the installer:

      .. code-block:: bash

         unzip 20261222_WMX3_v3.7_Linux_x86.zip
         sudo dpkg -i wmx3-installer_x86.deb
         sudo dpkg -i wmx3-robot-installer_x86.deb


   .. tab-item:: arm64
      :sync: arm64

      **Download WMX3** from the terminal:

      .. code-block:: bash

         sudo apt install -y wget unzip
         wget -N https://github.com/movensys/wmx-r2-doc/releases/download/wmx3-release-0.4/20261222_WMX3_v3.7_Linux_ARM64.zip

      **Install WMX3** — extract the archive and run the installer:

      .. code-block:: bash

         unzip 20261222_WMX3_v3.7_Linux_ARM64.zip
         sudo dpkg -i wmx3-installer_arm64.deb
         sudo dpkg -i wmx3-robot-installer_arm64.deb 

The installer places the WMX3 runtime at ``/opt/wmx3/``. Confirm the required
headers and libraries are present:

.. code-block:: bash

   ls /opt/wmx3/include/WMX3Api.h
   ls /opt/wmx3/lib/libwmx3api.a
   ls /opt/wmx3/lib/libimdll.so

All files must exist before proceeding. If any are missing, re-run the installer
or contact your MOVENSYS representative.

.. _computer-setup-isolate:

2. Isolate cores for WMX
------------------------

Determinism comes from dedicating CPU cores to the WMX real-time threads and
keeping housekeeping work off them. The examples below reserve core ``3`` for the
control loop and core ``2`` for the universal NIC kernel driver, so both cores
are isolated on every platform.

The kernel parameters are the same on every CPU architecture; only where you
put them depends on the bootloader your system uses. Select the tab that matches
your bootloader:

.. code-block:: text

   isolcpus=2,3 nohz_full=2,3 rcu_nocbs=2,3 irqaffinity=0,1 acpi_irq_nobalance noirqbalance

.. tab-set::

   .. tab-item:: GRUB
      :sync: grub

      Most PCs and servers boot with GRUB. Edit ``/etc/default/grub`` and set
      ``GRUB_CMDLINE_LINUX``:

      .. code-block:: text

         GRUB_CMDLINE_LINUX="quiet splash isolcpus=2,3 nohz_full=2,3 rcu_nocbs=2,3 irqaffinity=0,1 acpi_irq_nobalance noirqbalance"

      Apply the change and reboot:

      .. code-block:: bash

         sudo update-grub
         sudo reboot

   .. tab-item:: U-Boot / extlinux
      :sync: extlinux

      Many embedded boards boot with U-Boot/extlinux. **Append** the isolation
      parameters to the ``APPEND`` line in ``/boot/extlinux/extlinux.conf``:

      .. code-block:: text

         isolcpus=2,3 nohz_full=2,3 rcu_nocbs=2,3 irqaffinity=0,1 acpi_irq_nobalance noirqbalance

      Then reboot:

      .. code-block:: bash

         sudo reboot

.. tip:: **Tighter timing on Intel Core Ultra.**

   For the most consistent latency, use this line in
   ``GRUB_CMDLINE_LINUX_DEFAULT`` instead:

   .. code-block:: text

      GRUB_CMDLINE_LINUX_DEFAULT="isolcpus=managed_irq,domain,2,3 nohz_full=2,3 rcu_nocbs=2,3 irqaffinity=0,1 intel_pstate=disable processor.max_cstate=1 idle=poll"

   - ``idle=poll`` uses more power to get lower latency. Measure with
     ``cyclictest`` to confirm it helps on your hardware.
   - Core Ultra chips mix P-cores, E-cores and LP-E-cores. Pin the control
     loop to isolated **P-cores**.

**Pin the WMX engine to the isolated core.** Isolating the core keeps other work
off it; you still have to tell the WMX engine to run there. Edit
``/opt/wmx3/Module.ini`` and set ``CpuAffinity`` to a hexadecimal bit mask where
each bit selects a core. Core 3 is bit 3 — ``0b00001000`` — which is ``0x08`` in
hexadecimal, so use ``08``:

.. code-block:: ini

   CpuAffinity = 08

3. Set the WMX3 platform
----------------------------

WMX3 loads a *platform* that decides whether the engine drives real hardware
over EtherCAT or runs against a simulated bus. The platforms are declared in
``/opt/wmx3/Module.ini``; enable the one you want with ``disable = 0`` and turn
the other off with ``disable = 1``. Select the tab that matches how you want to
run the engine.

.. tab-set::

   .. tab-item:: EtherCAT

      Drive real servo drives over EtherCAT. Enable the EtherCAT platform and
      disable the simulation platform:

      .. code-block:: ini

         [Platform 0]
         Location = ./platform/ethercat
         DllName = ec_platform.so
         NumOfMaster = 1
         disable = 0

         [Platform 1]
         Location = ./platform/simu
         DllName = simu_platform.so
         NumOfMaster = 1
         disable = 1

   .. tab-item:: Simulation

      Run the engine against a simulated bus with no hardware attached. Enable
      the simulation platform and disable the EtherCAT platform:

      .. code-block:: ini

         [Platform 0]
         Location = ./platform/ethercat
         DllName = ec_platform.so
         NumOfMaster = 1
         disable = 1

         [Platform 1]
         Location = ./platform/simu
         DllName = simu_platform.so
         NumOfMaster = 1
         disable = 0

4. Change the cyclic period
----------------------------------

Modify ``/opt/wmx3/platform/ethercat/ec_network.def``:

.. code-block:: ini

   [Master 0]
   CommCycle=1000   ; microseconds (1000 µs = 1 ms)

.. note::

   **Jetson arm64 developer kits.**

   1. Lengthen the cycle to ``CommCycle=2000`` (2 ms). The NICs on some
      developer kits cannot sustain a 1 ms cycle.
   2. Raise the transmission timeout from the default ``TransmitTimeout=500``
      to ``TransmitTimeout=1500``. Some developer kit boards are slower to
      transmit EtherCAT packets.

5. Configure the EtherCAT NIC
---------------------------------

WMX3's EtherCAT platform (``ec_platform.so``) sends and receives frames either
through a NIC-driver DLL (``Sock_raw``, ``AF_XDP``, and ``DPDK``) or through a dedicated real-time NIC kernel driver
(``rt_*.ko``). Pick the driver that matches your transport:

.. list-table::
   :header-rows: 1
   :widths: 22 42 36

   * - Driver
     - Transport
     - Runtime prerequisites
   * - ``ndd_sock_raw.so``
     - Linux ``AF_PACKET`` / ``SOCK_RAW`` socket
     - ``CAP_NET_RAW`` (typically root)
   * - ``ndd_af_xdp.so``
     - AF_XDP socket / XSK (kernel fast path)
     - ``CAP_NET_RAW`` + ``CAP_NET_ADMIN``/``CAP_BPF`` (root)
   * - ``ndd_dpdk.so``
     - DPDK poll-mode driver (kernel bypass)
     - Hugepages, NIC bound to ``vfio-pci``/``uio``
   * - ``rt_*.ko`` (dedicated)
     - Dedicated NIC, real-time kernel driver from wmx-nic-driver (lowest
       latency)
     - Tested Intel/Realtek NIC, PREEMPT_RT kernel, driver built for the
       running kernel
   * - ``ndd_vnw.so``
     - Virtual network (no hardware)
     - None

.. _nic-driver-ros-distro:

.. important:: **In the container, AF_XDP and DPDK need ROS 2 Jazzy.**

   WMX is installed on the host, but the WMX R2 launch files start the engine
   **inside** ``wmx_r2_container``. The engine then loads the NIC driver with
   the libraries of the container, not of the host.

   ``ndd_af_xdp.so`` needs ``libxdp.so.1``, and ``ndd_dpdk.so`` needs DPDK 24
   (``librte_ethdev.so.24``). Ubuntu 24.04 (Jazzy) has these packages. Ubuntu
   22.04 (Humble) does not.

   .. list-table::
      :header-rows: 1
      :widths: 40 30 30

      * - Driver
        - Jazzy container
        - Humble container
      * - ``ndd_sock_raw.so``
        - Yes
        - Yes
      * - ``ndd_af_xdp.so``
        - Yes
        - No
      * - ``ndd_dpdk.so``
        - Yes
        - No
      * - ``rt_*.ko`` (dedicated)
        - Yes
        - Yes

   The Jazzy image already includes the libraries. On Humble, use ``sock_raw``
   or a dedicated ``rt_*.ko`` driver.

   The install commands in the tabs below are for the **host**, and need Ubuntu
   24.04. Use them when you start the engine on the host, for example with
   ``wmx3-start-engine``. For DPDK, the host also needs the ``dpdk`` package
   for ``dpdk-devbind.py``.

Set the driver configuration of the real-time network device (``[rtnd0]`` for the first device) in
``/opt/wmx3/platform/ethercat/PrtTcpip.ini``.

.. tip:: **Start with sock_raw.**

   ``sock_raw`` works with any NIC that Linux supports and needs no extra
   setup, so use it for the first bring-up. Move to ``af_xdp``, ``dpdk`` or the
   dedicated ``rt_*.ko`` driver only after the bus runs and you need lower
   latency or jitter.

.. tab-set::

   .. tab-item:: sock_raw

      ``ndd_sock_raw.so`` sends and receives EtherCAT frames through a standard
      Linux ``AF_PACKET`` / ``SOCK_RAW`` socket, so the NIC keeps its normal
      kernel driver and needs no extra setup.

      Configure the port in ``PrtTcpip.ini``:

      .. code-block:: ini

         [rtnd0]
         UseNicDrvDll=ndd_sock_raw.so
         ifname=enp4s0           ; kernel interface to bind (required)
         rxprio=97               ; RX thread SCHED_FIFO priority (<=0 = default sched)
         rxcore=2                ; pin RX poll loop to an ISOLATED core

   .. tab-item:: af_xdp

      ``ndd_af_xdp.so`` sends and receives EtherCAT frames through an AF_XDP
      socket (XSK), a kernel fast path: the NIC keeps its normal kernel driver,
      so no vfio bind and no hugepages are needed.

      Install the dependencies:

      .. code-block:: bash

         sudo apt update && sudo apt install -y libxdp1

      An XSK receives only on the RX queue it is bound to, so collapse the NIC
      to a single queue first:

      .. code-block:: bash

         sudo ethtool -L enp3s0 combined 1     # one queue -> use queue=0

      Configure the port in ``PrtTcpip.ini``:

      .. code-block:: ini

         [rtnd0]
         UseNicDrvDll=ndd_af_xdp.so
         ifname=enp3s0           ; kernel interface to bind (required)
         queue=0                 ; XSK binds to this RX queue
         xdpmode=skb             ; skb=generic | drv=native | zerocopy=native+ZC
         rxprio=97               ; RX thread SCHED_FIFO priority
         rxcore=2                ; pin RX poll loop to an ISOLATED core
         rxbusy=0                ; 0 = poll()/sleep (safe on a shared core)
                                 ; 1 = busy-poll (needs a dedicated isolated core)

   .. tab-item:: dpdk

      DPDK bypasses the kernel network stack, so reserve hugepages and bind the
      NIC to a userspace driver **before** starting the WMX3 engine.

      Install the dependencies:

      .. code-block:: bash

         sudo apt update && sudo apt install -y librte-ethdev24 dpdk

      Reserve hugepages (2 GB as 1024 pages of 2 MB):

      .. code-block:: bash

         echo 1024 | sudo tee /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages
         grep -i hugepages_ /proc/meminfo         # expect HugePages_Total: 1024

      On x86-64, the container mounts ``/dev/hugepages`` from the host. The
      arm64 compose file does not mount it.

      Bind the EtherCAT NIC to ``vfio-pci`` (find the PCI address with
      ``dpdk-devbind.py --status``; pick a port that is not your management
      link, because the bound interface disappears from the kernel):

      .. code-block:: bash

         sudo modprobe vfio-pci
         sudo dpdk-devbind.py --bind=vfio-pci 0000:03:00.0
         dpdk-devbind.py --status 

      Select the port in ``PrtTcpip.ini``. ``ifname`` is ignored; the port is
      chosen by id, pinned deterministically with an EAL allowlist:

      .. code-block:: ini

         [rtnd0]
         UseNicDrvDll=ndd_dpdk.so
         dpdk_dev=0000:03:00.0     ; allowlist the exact device, becomes port 0
         rxprio=97               ; RX thread SCHED_FIFO priority
         rxcore=2                ; pin RX poll loop to an ISOLATED core

      Binding does not survive a reboot, so re-run ``modprobe`` and the bind
      after each boot or automate them.

      DPDK needs time to set up the port before communication starts. The
      engine node waits 5 seconds for this by default; see
      ``communication_start_delay_sec`` in
      :doc:`../api_reference/wmx_r2_package`.

   .. tab-item:: dedicated (rt_*.ko)

      ``rt_*.ko`` is a real-time NIC kernel driver from
      `wmx-nic-driver <https://github.com/movensys/wmx-nic-driver>`_. It takes
      the EtherCAT port away from Linux and gives it to WMX as a dedicated
      port.

      **Why it has the lowest latency.** The driver controls the NIC directly
      and the port is used only by WMX, so frames skip the shared Linux network
      stack and its jitter.

      **Why it is not the default.** It is tested only on the network cards in
      the table below and on specific kernel versions, and you must rebuild it
      yourself every time the kernel changes.

      .. list-table::
         :header-rows: 1
         :widths: 20 80

         * - Driver
           - Network card
         * - ``rt_e1000``
           - Intel 8254x (old cards)
         * - ``rt_e1000e``
           - Intel 8257x/8258x, I217, I218, I219
         * - ``rt_igb``
           - Intel 82575/82576/82580, I210, I211, I350, I354
         * - ``rt_igc``
           - Intel I220, I221, I225 (LM/V/I/K/IT), I226
         * - ``rt_r8168``
           - Realtek RTL8111/8168/8411
         * - ``rt_r8126``
           - Realtek RTL8126

      **a. Download** the driver source on the IPC:

      .. code-block:: bash

         sudo apt install -y git
         git clone https://github.com/movensys/wmx-nic-driver.git
         cd wmx-nic-driver

      **b. Check the IPC.** The kernel must be PREEMPT_RT and the network
      card must be in the table above:

      .. code-block:: bash

         uname -r                        # kernel version
         cat /proc/version               # must show PREEMPT_RT
         lspci | grep -i ethernet        # your card must be in the table above

      The driver is built against the headers of the running kernel. Select
      the tab that matches how your kernel was installed:

      .. tab-set::

         .. tab-item:: Standard kernel

            The kernel was installed from a package (for example the
            PREEMPT_RT kernel from :doc:`computer_setup`). Run the setup
            script. It installs the build tools (``make``, ``gcc``) and the
            headers of the running kernel, and checks that they match
            ``uname -r``:

            .. code-block:: bash

               sudo ./setup_wmx-nic-driver.sh   # must print "Setup OK"

         .. tab-item:: Custom BSP + RT kernel

            The BSP and the RT kernel were patched and built on a **host PC**
            and then flashed to the IPC (for example Jetson). The setup script
            cannot download headers for this kernel, so you must provide the
            kernel build yourself.

            You need these files from the kernel build that you flashed:

            .. list-table::
               :header-rows: 1
               :widths: 30 35 35

               * - File
                 - Where on the host PC
                 - Why
               * - Kernel source (with your RT patches)
                 - The kernel source folder
                 - The driver is built against it
               * - ``.config``
                 - The kernel output folder
                 - The driver must use the same kernel settings
               * - ``Module.symvers``
                 - The kernel output folder
                 - Without it the driver builds but may not load
               * - Kernel release name
                 - ``include/config/kernel.release`` in the kernel output
                   folder
                 - To check that it matches the IPC

            The *kernel output folder* is the folder given with ``O=`` when
            the kernel was built. If no ``O=`` was used, it is the kernel
            source folder. The device tree, the rootfs and the cross compiler
            are **not** needed.

            **On the host PC**, after you build the kernel that you flash:

            .. code-block:: bash

               KSRC=<kernel source folder>
               KOUT=<kernel output folder>      # same as KSRC if no O= was used

               tar czf ~/kernel-src.tgz -C ${KSRC} --exclude=.git .
               cp ${KOUT}/.config        ~/kernel.config
               cp ${KOUT}/Module.symvers ~/Module.symvers
               cat ${KOUT}/include/config/kernel.release   # write it down

            Copy ``kernel-src.tgz``, ``kernel.config`` and ``Module.symvers``
            to the home folder on the IPC (for example with ``scp`` or a USB
            stick).

            **On the IPC**, prepare the kernel folder:

            .. code-block:: bash

               uname -r                          # must match kernel.release from the host PC

               sudo mkdir -p /usr/src/linux-$(uname -r)
               cd /usr/src/linux-$(uname -r)
               sudo tar xzf ~/kernel-src.tgz

               sudo make mrproper                # remove files built on the host PC
               sudo cp ~/kernel.config  .config
               sudo cp ~/Module.symvers .
               sudo make modules_prepare         # build the kernel tools for the IPC

               cat include/config/kernel.release # must match uname -r

            If ``kernel.release`` does not match ``uname -r``, the driver will
            not load. The name is ``<kernel version><CONFIG_LOCALVERSION><LOCALVERSION>``;
            add the missing end part with ``LOCALVERSION``. For example, if
            only ``+`` is missing:

            .. code-block:: bash

               sudo make LOCALVERSION=+ modules_prepare

            Go back to the ``wmx-nic-driver`` folder and run the setup script.
            It links the prepared kernel folder:

            .. code-block:: bash

               cd ~/wmx-nic-driver
               sudo ./setup_wmx-nic-driver.sh   # must print "Setup OK"

            .. tip::

               Redo these steps every time you build and flash a new kernel.
               Files from another kernel build do not work, even with the same
               version number.

      **c. Build** all drivers against the running kernel:

      .. code-block:: bash

         sudo ./build_wmx-nic-driver.sh

      The built drivers are saved in ``releasefiles/ko/rt_*.ko``.

      **d. Deploy** the drivers into WMX3. This replaces every ``rt_*.ko``
      in ``/opt/wmx3/platform/ethercat``:

      .. code-block:: bash

         sudo ./deploy_wmx-nic-driver.sh

      **e. Set the port location.** Find the PCI address of the EtherCAT
      port:

      .. code-block:: bash

         lspci | grep -i ethernet

      Write the address as ``Location`` in ``PrtTcpip.ini``. Use decimal
      numbers separated with ``;``, and leave ``UseNicDrvDll`` out of the
      section.

      .. code-block:: ini

         [rtnd0]
         Location=2;1;0          ; x86 example: 02:00.0
         ;Location=8;1;0;0       ; arm64 example: 0008:01:00.0

      Use one ``[rtndN]`` section for each EtherCAT master. If the log says
      the driver is not found, add ``Driver=<name>`` (``e1000``, ``e1000e``,
      ``igb``, ``igc``, ``r8168`` or ``r8126``).

      **f. Give the port back to Linux** (only when you stop using it for
      EtherCAT). Comment out the ``Location`` line, then unbind the RT driver
      and bind the normal Linux driver. Read the PCI address, the
      ``Kernel driver in use`` (``rt_<driver>``) and the ``Kernel modules``
      (normal driver) from:

      .. code-block:: bash

         lspci -D -k | grep -A3 -i ethernet

      Example for an Intel I226 at ``0000:02:00.0``:

      .. code-block:: bash

         echo 0000:02:00.0 | sudo tee /sys/bus/pci/drivers/rt_igc/unbind
         echo 0000:02:00.0 | sudo tee /sys/bus/pci/drivers/igc/bind
         sudo rmmod rt_igc

   .. tab-item:: vnw

      The virtual-network driver needs no hardware and takes no transport keys.
      The engine reads its virtual slave list from the same section:

      .. code-block:: ini

         [rtnd0]
         UseNicDrvDll=ndd_vnw.so
         numofslaves=1           ; number of virtual slaves (0 = empty network)

6. Test the WMX runtime
---------------------------

.. warning:: **Use a single, free servo motor for a first bring-up.**

   The motor must not be mounted in anything: no wheel, no robot arm, no
   gearbox and no load of any kind. The commands below enable the servo, and
   the shaft can turn at any moment. Leave it free to spin, and keep hands and
   cables clear of it.

Connect the EtherCAT slave hardware to the configured NIC, power it on, then
run the WMX3 command line tools to bring the engine up, scan the bus, and
enable the servo:

.. code-block:: bash

   cd /opt/wmx3/bin/
   sudo ./wmx3-start-engine     # start the WMX3 engine
   sudo ./wmx3-start-comm       # start cyclic EtherCAT communication
   sudo ./wmx3-ec-scan          # scan the bus for slaves
   sudo ./wmx3-ec-state         # show the EtherCAT master/slave state
   sudo ./wmx3-clear-alarm      # clear any drive alarms
   sudo ./wmx3-servo-on         # enable the servos

If you can hear the servo buzz, the engine is running and the EtherCAT bus is
up.

.. code-block:: bash

   sudo ./wmx3-stop-engine      # stop the engine when done

7. Uninstall WMX runtime
---------------------------

.. code-block:: bash

   # this will delete /opt/wmx3/ and all its contents, including the license file
   sudo dpkg --purge wmx3-robot-installer
   sudo dpkg --purge wmx3-installer
