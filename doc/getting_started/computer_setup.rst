Computer Setup
==============

WMX R2 needs a real-time Linux kernel and Docker on the target computer before
you install the WMX R2 packages. ROS 2 itself is not installed on the host —
it lives in the container. This page lists the system requirements, then walks
through preparing the computer step by step.

Hardware Requirements
----------------------------

.. list-table::
   :header-rows: 1
   :widths: 20 40 40

   * - Component
     - Minimum
     - Recommended
   * - CPU
     - x86-64 or arm64
     - Intel Core Ultra Series 3 or NVIDIA Jetson Orin/Thor
   * - RAM
     - 4 GB
     - 8 GB or more
   * - Storage
     - 10 GB free
     - 20 GB free (including ROS2 + MoveIt2)
   * - NPU
     - Not required for base operation
     - Intel NPU for OpenVINO inference applications
   * - GPU
     - Not required for base operation
     - NVIDIA GPU with CUDA for Isaac cuMotion
   * - Network
     - One Ethernet port dedicated to EtherCAT
     - A dedicated port for EtherCAT plus a second port for internet

What is EtherCAT?
----------------------------

EtherCAT (Ethernet for Control Automation Technology) is a deterministic
real-time industrial Ethernet fieldbus. It links the controller (the *master*)
to the servo drives and I/O modules (the *slaves*) over a single daisy-chained
cable. On an industrial machine, EtherCAT carries the cyclic position and
velocity commands out to the servos and returns encoder feedback every control
cycle. A typical cycle runs once every 250 µs to 1 ms, depending on the
hardware.

The advantage is deterministic, low-latency synchronization. Distributed clocks
align all axes to within nanoseconds, cycle jitter stays small, and multi-axis
motion stays smooth and accurate. EtherCAT also runs over standard Ethernet
hardware and ordinary cabling, which gives that performance at a lower wiring
cost than legacy fieldbuses.

.. note:: **If a PC has an RJ45 Ethernet port, it can drive EtherCAT.**

   That is the whole hardware requirement. The master is software, so it uses
   the same ordinary Ethernet port any PC already has: no fieldbus card, no
   motion-control card and no special interface board. A desktop, a laptop, an
   industrial PC and a Jetson board are all equally usable. Give that port to
   EtherCAT alone, with no IP address assigned to it.


Real-Time OS requirements
----------------------------

A servo drive needs a new command at a fixed interval, for example one
every millisecond. Regular Linux is built to get as much work done as
possible, not to hit that interval exactly, so it may pause the servo
control loop for a few milliseconds to handle a network packet or a
background job. When that happens the next command arrives late and
misses its deadline. Even one missed deadline makes the motion jerk and
lose both accuracy and speed, and on a production line it can trip the
drives and stop the machine. A real-time OS, such as Linux with the
PREEMPT_RT patch, makes sure the motion code always runs on time even
when the computer is busy. That is why industrial motion systems run on
one.

Installing this real-time kernel is covered in the setup steps below,
and configuring it for use (isolating CPU cores for the WMX real-time
threads and tuning latency) is covered in :doc:`install_wmx_runtime`.

1. Install the base OS
----------------------

.. tab-set::

   .. tab-item:: General x86-64

      Install Ubuntu 22.04 or 24.04 the usual way with the standard Ubuntu
      installer, then update fully.

      - Ubuntu 22.04 LTS — `download <https://releases.ubuntu.com/jammy/>`__
      - Ubuntu 24.04 LTS — `download <https://releases.ubuntu.com/noble/>`__
      - Install guide — `Install Ubuntu desktop
        <https://ubuntu.com/tutorials/install-ubuntu-desktop#1-overview>`__

      .. code-block:: bash

         sudo apt update && sudo apt full-upgrade -y

      In firmware/BIOS, disable **Secure Boot** for now. Signing a custom
      kernel is extra work you can add later.

   .. tab-item:: Intel XPU x86-64

      Install Ubuntu 24.04 the usual way with the standard Ubuntu installer,
      then update fully.

      - Ubuntu 24.04 LTS — `download <https://releases.ubuntu.com/noble/>`__
      - Install guide — `Install Ubuntu desktop
        <https://ubuntu.com/tutorials/install-ubuntu-desktop#1-overview>`__

      .. code-block:: bash

         sudo apt update && sudo apt full-upgrade -y

      In firmware/BIOS, disable **Secure Boot** for now. Also review
      **C-states**, **SpeedStep**, and **Turbo**, plus any "low-power E-core"
      options; you will likely pin these down later for latency (see
      :ref:`core isolation <computer-setup-isolate>`).

   .. tab-item:: NVIDIA Jetson arm64

      The Jetson developer kit's built-in eMMC storage is small.
      To add this storage capacity, install an NVMe SSD card in the Jetson
      developer kit's carrier board (in the M.2 Key M slot) before flashing,
      then flash the OS onto the SSD.

      In SDK Manager, select the NVMe SSD as the storage device so JetPack is
      installed on the SSD rather than the eMMC.

      - `Install Jetson with SDK Manager
        <https://docs.nvidia.com/sdk-manager/install-with-sdkm-jetson/index.html>`__

2. Install the real-time kernel
-------------------------------

Install a PREEMPT_RT kernel for your target. Configuring it for use (isolating
CPU cores for the WMX real-time threads and tuning latency) is covered in
:doc:`install_wmx_runtime`.

.. tab-set::

   .. tab-item:: General x86-64

      Build the kernel image once, then deploy the same image to every IPC of
      the same model:

      - **Part A, build the image:** once, on one computer. This can be the
        first IPC.
      - **Part B, deploy the image:** on every IPC. Nothing is compiled there.

      The image is a folder with two ``.deb`` packages, the kernel and its
      headers. Build it on the same Ubuntu release (22.04 or 24.04) that the IPCs
      run.

      .. rubric:: Part A: Build the image (once)

      **Install build dependencies:**

      .. code-block:: bash

         sudo apt update
         sudo apt install -y build-essential libncurses-dev bison flex libssl-dev \
              libelf-dev libdw-dev debhelper gawk python3 bc zstd kmod cpio rsync git wget \
              gnupg2

      **Choose the kernel version:**

      .. tab-set::

         .. tab-item:: Kernel >= 6.12
            :sync: kernel-mainline-rt

            Pick a release from `kernel.org <https://www.kernel.org/>`__,
            preferably a longterm (LTS) one:

            .. code-block:: bash

               export KVER=6.12.123

            Use the version exactly as kernel.org lists it, not the output of
            ``uname -r``. Ubuntu's ``7.0.0-56-generic``, for example, is a
            distro version: kernel.org has no ``7.0.0``, only ``7.0`` and
            ``7.0.1`` to ``7.0.14``. ``KVER`` does not have to match the
            running kernel.

         .. tab-item:: Kernel < 6.12
            :sync: kernel-rt-patch

            Pick a ``KVER`` that has a matching RT patch and set ``RTVER`` to
            its revision. Browse the
            `RT patch index <https://mirrors.edge.kernel.org/pub/linux/kernel/projects/rt/>`__,
            or list the patches for a kernel series (here 6.6):

            .. code-block:: bash

               wget -qO- https://mirrors.edge.kernel.org/pub/linux/kernel/projects/rt/6.6/ | grep -oE 'patch-[0-9.]+-rt[0-9]+' | sort -uV
               export KVER=6.6.165 RTVER=rt87

      **Fetch, verify, and extract the kernel:**

      .. code-block:: bash

         mkdir -p ~/rt-build && cd ~/rt-build
         wget -N https://cdn.kernel.org/pub/linux/kernel/v${KVER%%.*}.x/linux-${KVER}.tar.xz \
                 https://cdn.kernel.org/pub/linux/kernel/v${KVER%%.*}.x/linux-${KVER}.tar.sign
         gpg2 --locate-keys torvalds@kernel.org gregkh@kernel.org
         xz -dk linux-${KVER}.tar.xz
         gpg2 --verify linux-${KVER}.tar.sign linux-${KVER}.tar   # "not certified" warning is normal
         tar xf linux-${KVER}.tar && cd linux-${KVER}

      **Add the RT code:**

      .. tab-set::

         .. tab-item:: Kernel >= 6.12
            :sync: kernel-mainline-rt

            PREEMPT_RT is already in the source. Only tag the version:

            .. code-block:: bash

               echo "-rt" > localversion-rt

         .. tab-item:: Kernel < 6.12
            :sync: kernel-rt-patch

            Fetch, verify, and apply the RT patch (6.6 patches are signed by
            Clark Williams):

            .. code-block:: bash

               wget -N -P .. https://cdn.kernel.org/pub/linux/kernel/projects/rt/${KVER%.*}/patch-${KVER}-${RTVER}.patch.xz \
                             https://cdn.kernel.org/pub/linux/kernel/projects/rt/${KVER%.*}/patch-${KVER}-${RTVER}.patch.sign
               gpg2 --locate-keys clrkwllms@kernel.org
               xz -dk ../patch-${KVER}-${RTVER}.patch.xz
               gpg2 --verify ../patch-${KVER}-${RTVER}.patch.sign ../patch-${KVER}-${RTVER}.patch
               patch -p1 < ../patch-${KVER}-${RTVER}.patch

      **Configure PREEMPT_RT.** This starts from the running Ubuntu kernel's
      config. If you build on a different computer, run it with the stock Ubuntu
      kernel, whose config includes drivers for most hardware:

      .. code-block:: bash

         cp /boot/config-$(uname -r) .config
         make olddefconfig
         scripts/config --enable EXPERT   # PREEMPT_RT is hidden without it
         scripts/config --disable PREEMPT_VOLUNTARY --disable PREEMPT \
                        --disable PREEMPT_DYNAMIC --enable PREEMPT_RT
         # avoid distro signing-cert traps for a personal build
         scripts/config --set-str SYSTEM_TRUSTED_KEYS "" \
                        --set-str SYSTEM_REVOCATION_KEYS ""
         scripts/config --disable MODULE_SIG
         make olddefconfig
         grep '^CONFIG_PREEMPT_RT=y' .config   # expect a match

      **Build the packages and collect them in one folder:**

      .. code-block:: bash

         make -j"$(nproc)" bindeb-pkg &&
         KREL=$(cat include/config/kernel.release) &&
         IMAGE=~/rt-kernel-${KREL} &&
         mkdir -p "$IMAGE" && rm -f "$IMAGE"/*.deb &&
         cp "$(ls -t ../linux-image-${KREL}_*.deb | head -1)" \
            "$(ls -t ../linux-headers-${KREL}_*.deb | head -1)" "$IMAGE"/ &&
         (cd "$IMAGE" && sha256sum *.deb > SHA256SUMS) &&
         ls -lh "$IMAGE"

      The folder, for example ``~/rt-kernel-6.12.123-rt``, is your image. Keep a
      copy of it, so that you never have to build it again for this model.

      .. rubric:: Part B: Deploy the image (every IPC)

      **Copy the folder to the IPC**, over the network or with a USB drive. Skip
      this on the computer that built it:

      .. code-block:: bash

         scp -r ~/rt-kernel-6.12.123-rt <user>@<ipc-address>:~/

      **On the IPC, check and install the image.** Set ``KREL`` to the version in
      the folder name:

      .. code-block:: bash

         export KREL=6.12.123-rt
         cd ~/rt-kernel-${KREL} &&
         sha256sum -c SHA256SUMS &&
         sudo apt update &&
         sudo apt install -y ./linux-image-${KREL}_*.deb ./linux-headers-${KREL}_*.deb \
              rt-tests stress-ng

      **Check Secure Boot.** The image is not signed, so it does not start while
      Secure Boot is enforced:

      .. code-block:: bash

         mokutil --sb-state

      If it prints ``SecureBoot disabled``, or says the system doesn't support
      Secure Boot, continue with the next step. If it prints only
      ``SecureBoot enabled``, turn off the check from the terminal:

      .. code-block:: bash

         sudo mokutil --disable-validation   # choose a one-time password, 8 to 16 characters

      This takes effect at the next reboot, which is part of the next step. It
      needs a monitor and keyboard on the IPC, not SSH. At the blue
      **MOK management** screen:

      #. Press any key within 10 seconds.
      #. Select **Change Secure Boot state**.
      #. Enter the password characters it asks for, for example "character 3".
      #. Select **Yes**, then **Reboot**.

      ``mokutil --sb-state`` then also prints ``SecureBoot validation is disabled
      in shim``. The BIOS setting itself stays enabled, which is fine. If you
      missed the screen, run the command and reboot again. To turn the check back
      on later, use ``sudo mokutil --enable-validation``.

      To disable Secure Boot in the BIOS instead, open the BIOS from the terminal
      with ``sudo systemctl reboot --firmware-setup``.

      **Make it the default kernel, then reboot.** Without this, GRUB starts the
      kernel with the highest version number, which can be Ubuntu's own kernel:

      .. code-block:: bash

         ROOT=$(findmnt -no UUID /)
         echo "GRUB_DEFAULT=\"gnulinux-advanced-${ROOT}>gnulinux-${KREL}-advanced-${ROOT}\"" |
              sudo tee /etc/default/grub.d/99-rt-kernel.cfg
         sudo update-grub && sudo reboot

      After the reboot, ``uname -r`` shows ``KREL`` and ``uname -v`` contains
      ``PREEMPT_RT``.

      .. important::

         - Finish one IPC first, including :ref:`the latency test
           <computer-setup-verify>`, before you deploy to the others.
         - Check **Secure Boot** on every IPC. The setting is not part of the
           image.
         - The image holds only the kernel. BIOS settings, the NVIDIA driver
           below, and the core isolation and network card setup in
           :doc:`install_wmx_runtime` are done on each IPC.

      .. dropdown:: Fix the NVIDIA GPU driver (only if the target has an NVIDIA GPU)
         :animate: fade-in-slide-down

         NVIDIA's kernel-module build refuses to compile against a PREEMPT_RT
         kernel: it aborts on a ``PREEMPT_RT`` presence check, so after booting
         the RT kernel the GPU comes up with no driver (``nvidia-smi`` fails).
         Rebuild the driver through DKMS with that check bypassed
         (``IGNORE_PREEMPT_RT_PRESENCE=1``). Do this while booted into the RT
         kernel, so ``uname -r`` reports it.

         Install DKMS, the open NVIDIA driver (``-open``), and confirm the RT
         kernel headers installed from the image above are present:

         .. code-block:: bash

            sudo apt install -y dkms
            sudo apt install -y nvidia-driver-580-open   # open kernel modules
            ls /lib/modules/$(uname -r)/build            # headers for the running RT kernel

         The driver source lands in ``/usr/src/nvidia-<version>/``. Add the RT
         bypass to the ``MAKE`` line of its ``dkms.conf``:

         .. code-block:: bash

            NVER=$(dpkg -l | grep -oP 'nvidia-kernel-source-\d+(-open)?\s+\K[0-9.]+' | head -1)
            sudo sed -i 's|^MAKE=.*|MAKE="IGNORE_PREEMPT_RT_PRESENCE=1 make -j$(nproc) modules SYSSRC=${kernel_source_dir}"|' \
                 /usr/src/nvidia-${NVER}/dkms.conf
            grep IGNORE_PREEMPT_RT_PRESENCE /usr/src/nvidia-${NVER}/dkms.conf   # expect a match

         Build and install the modules for the running RT kernel, then load and
         verify:

         .. code-block:: bash

            sudo dkms add "nvidia/${NVER}" 2>/dev/null || true
            sudo dkms install --force "nvidia/${NVER}" -k "$(uname -r)"
            sudo modprobe nvidia nvidia-drm nvidia-uvm
            nvidia-smi

         .. note::

            Secure Boot was disabled in the base OS step, so the freshly built
            modules load unsigned. If you later re-enable Secure Boot, enroll a
            MOK and sign the NVIDIA modules, or they will be refused at load.

   .. tab-item:: Intel XPU x86-64

      Build the RT kernel from Intel's
      `mainline-tracking <https://github.com/intel/mainline-tracking>`_ tree,
      which carries the platform enablement for current Intel silicon.

      **Install build dependencies:**

      .. code-block:: bash

         sudo apt update
         sudo apt install -y build-essential libncurses-dev bison flex libssl-dev \
              libelf-dev bc dwarves zstd git fakeroot

      **Clone the tree and check out the target branch:**

      .. code-block:: bash

         git clone https://github.com/intel/mainline-tracking.git
         cd mainline-tracking
         git checkout linux/v6.17   # or the latest v6.17 tag on that branch

      .. note::

         Intel Core Ultra Series 3 Linux support is in active flux. Pin the exact
         commit/tag you build so you can reproduce it, and expect to rebuild
         as fixes land.

      **Start from your running config plus Intel defaults, then enable RT:**

      .. code-block:: bash

         cp /boot/config-$(uname -r) .config
         make olddefconfig
         ./scripts/config --enable PREEMPT_RT
         ./scripts/config --disable PREEMPT_VOLUNTARY --disable PREEMPT --disable PREEMPT_NONE
         make olddefconfig                       # resolves the RT dependency chain
         grep PREEMPT_RT .config                 # expect CONFIG_PREEMPT_RT=y

      **Clear the distro signing keys for a personal build:**

      .. code-block:: bash

         ./scripts/config --set-str SYSTEM_TRUSTED_KEYS ""
         ./scripts/config --set-str SYSTEM_REVOCATION_KEYS ""
         make olddefconfig
         grep -E 'SYSTEM_TRUSTED_KEYS|SYSTEM_REVOCATION_KEYS' .config

      **Build the ``.deb`` packages:**

      .. code-block:: bash

         sudo apt update
         sudo apt install -y debhelper libdw-dev gawk
         make -j"$(nproc)" bindeb-pkg LOCALVERSION=-preempt-rt DPKG_FLAGS=-d
         ls -1 ~/linux-image-*preempt-rt*.deb ~/linux-headers-*preempt-rt*.deb

      **Install (clean install/rollback) and reboot:**

      .. code-block:: bash

         sudo dpkg -i ../linux-image-*preempt-rt*.deb ../linux-headers-*preempt-rt*.deb &&
         sudo update-grub &&
         sudo reboot

      **Install the AI/accelerator stack** — once the RT kernel has booted,
      install the GPU/NPU drivers and inference runtimes for the platform:

      .. code-block:: bash

         sudo bash -c "$(wget -qLO - https://raw.githubusercontent.com/open-edge-platform/edge-developer-kit-reference-scripts/refs/heads/main/main_installer.sh)"

      .. note::

         The installer targets the stock HWE kernel; on a custom RT kernel the
         DKMS driver builds should work against your installed headers, but be
         ready to install the GPU/NPU drivers manually if the script balks.

   .. tab-item:: NVIDIA Jetson arm64

      First record the L4T release you flashed — you need it to match the
      correct real-time kernel:

      .. code-block:: bash

         cat /etc/nv_tegra_release   # e.g. R38 (release), REVISION: 4.x  ->  L4T r38.4

      The Jetson boards ship without a real-time kernel. Enable PREEMPT_RT by
      following NVIDIA's real-time kernel guide **for that L4T version** (for
      example, L4T r38.4):

      - `Jetson Real-Time Kernel
        <https://docs.nvidia.com/jetson/archives/r38.4/DeveloperGuide/SD/Kernel/RealTimeKernel.html>`__

      After installing and rebooting into the RT kernel, lock the board to
      maximum performance:

      .. code-block:: bash

         sudo /usr/bin/jetson_clocks
         sudo /usr/sbin/nvpmodel -m 0

      Then continue to the verification step below.

.. _computer-setup-verify:

3. Verify the real-time install
-------------------------------

Confirm the RT kernel is running, then run ``cyclictest`` to measure worst-case
latency. If ``cyclictest`` or ``stress-ng`` is missing, install them with:

.. code-block:: bash

   sudo apt install -y rt-tests stress-ng

.. code-block:: bash

   uname -r                  # RT kernel version (e.g. 6.15.0-rt2, or the Jetson L4T RT build)
   uname -v | grep PREEMPT_RT
   cat /sys/kernel/realtime  # 1
   lsb_release -a            # Ubuntu 22.04 or 24.04

   # baseline, then again under load (run the stressor in another terminal):
   #   stress-ng --cpu $(nproc) --io 4 --vm 2 --vm-bytes 1G --timeout 5m
   sudo cyclictest -m -S -p 90 -i 200 -d 0 -D 5m

Watch the **Max** latency. On a tuned PREEMPT_RT x86-64 machine you typically want the
worst case in the low tens of microseconds; high spikes point to firmware/SMI
or power-management issues to chase (BIOS C-states, SpeedStep, Turbo).

.. tip::

   For a longer soak test, keep the stressor running across all cores in one
   terminal and ``cyclictest`` in another for several hours, watching the max
   latency stay bounded.

4. Set the hostname
-------------------

.. code-block:: bash

   sudo hostnamectl set-hostname <new-host-name>
   sudo reboot

5. Install Docker
-----------------

Docker is used to run the containerized WMX R2 and perception workloads.
Follow the official `Install Docker Engine on Ubuntu
<https://docs.docker.com/engine/install/ubuntu/>`__ instructions, then add your
user to the ``docker`` group so you can run Docker without ``sudo``.

**Run Docker without sudo:**

.. code-block:: bash

   sudo usermod -aG docker $USER
   newgrp docker
