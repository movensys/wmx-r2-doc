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

      .. button-link:: https://github.com/movensys/wmx-r2/releases/download/release-0.3/20261113_WMX3_v3.7_Linux_x86.zip
         :color: primary
         :shadow:
         :class: wmx-download-btn

         Download WMX3 for x86-64

      **Install WMX3** — extract the archive and run the installer:

      .. code-block:: bash

         unzip 20261113_WMX3_v3.7_Linux_x86.zip
         sudo dpkg -i wmx3-installer_x86.deb
         sudo dpkg -i wmx3-robot-installer_x86.deb


   .. tab-item:: arm64
      :sync: arm64

      .. button-link:: https://github.com/movensys/wmx-r2/releases/download/release-0.3/20261113_WMX3_v3.7_Linux_ARM64.zip
         :color: primary
         :shadow:
         :class: wmx-download-btn

         Download WMX3 for arm64

      **Install WMX3** — extract the archive and run the installer:

      .. code-block:: bash

         unzip 20261113_WMX3_v3.7_Linux_ARM64.zip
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

.. tab-set::

   .. tab-item:: x86-64
      :sync: x86

      Edit ``/etc/default/grub`` and set ``GRUB_CMDLINE_LINUX``:

      .. code-block:: text

         GRUB_CMDLINE_LINUX="quiet splash isolcpus=2,3 nohz_full=2,3 rcu_nocbs=2,3 irqaffinity=0,1 acpi_irq_nobalance noirqbalance"

      Apply the change and reboot:

      .. code-block:: bash

         sudo update-grub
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

   .. tab-item:: arm64
      :sync: arm64

      Most arm64 boards boot with U-Boot/extlinux, not GRUB. **Append** the
      isolation parameters to the ``APPEND`` line in
      ``/boot/extlinux/extlinux.conf``:

      .. code-block:: text

         isolcpus=2,3 nohz_full=2,3 rcu_nocbs=2,3 irqaffinity=0,1 acpi_irq_nobalance noirqbalance

      Then reboot:

      .. code-block:: bash

         sudo reboot

      If your arm64 board boots with GRUB, follow the x86-64 steps instead.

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

WMX3's EtherCAT platform (``ec_platform.so``) sends and receives frames through
a NIC-driver DLL. Pick the driver that matches your transport:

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
   * - ``ndd_vnw.so``
     - Virtual network (no hardware)
     - None
   * - ``rt_igb.ko`` / ``rt_igc.ko``
     - Dedicated real-time kernel driver for Intel ``igb`` (e.g. i210) /
       ``igc`` (e.g. i225, i226) NICs
     - Driver built for the exact kernel and NIC of the target PC
       (**requires MOVENSYS support**)

Set the driver configuration of the real-time network device (``[rtnd0]`` for the first device) in
``/opt/wmx3/platform/ethercat/PrtTcpip.ini``. The ``UseNicDrvDll`` key selects
the driver; each driver reads its own keys from the same section.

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

      Reserve hugepages (2 GB as 1024 pages of 2 MB):

      .. code-block:: bash

         echo 1024 | sudo tee /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages
         grep -i hugepages_ /proc/meminfo         # expect HugePages_Total: 1024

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

   .. tab-item:: vnw

      The virtual-network driver needs no hardware and takes no transport keys.
      The engine reads its virtual slave list from the same section:

      .. code-block:: ini

         [rtnd0]
         UseNicDrvDll=ndd_vnw.so
         numofslaves=1           ; number of virtual slaves (0 = empty network)

   .. tab-item:: dedicated (rt_igb / rt_igc)

      .. important:: **The dedicated NIC driver requires MOVENSYS support.**

         ``rt_igb.ko`` and ``rt_igc.ko`` are kernel modules. They must be built
         for the exact kernel version and NIC model of your PC, so they are
         not shipped ready to use. Contact MOVENSYS to have the driver built
         and set up for your PC. Once it works on one PC, the same driver can
         be copied to other PCs of the same model running the same kernel.
         The universal drivers above (``sock_raw``, ``af_xdp``, ``dpdk``) need
         no such support.

      After MOVENSYS has installed the driver, connect the EtherCAT cable to
      the EtherCAT port and find the PCI address of its Ethernet controller:

      .. code-block:: bash

         lspci | grep -i ethernet

      For example, ``02:00.0 Ethernet controller`` on x86, or
      ``0008:01:00.0 Ethernet controller`` on arm64.

      Put that address as ``Location`` in
      ``/opt/wmx3/platform/ethercat/PrtTcpip.ini``:

      .. code-block:: ini

         Location=2;1;0          ; x86 example   (02:00.0)
         Location=8;1;0;0        ; arm64 example (0008:01:00.0)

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
