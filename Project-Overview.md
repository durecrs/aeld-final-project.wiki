# Project Overview – Virtual GPIO Web Controller

## Overview
The goal of this project is to build an embedded Linux image with **Buildroot** for an emulated ARM64 board (QEMU). The image lets a user monitor and control GPIO lines from a **web browser**.

The board has no physical pins, so the Linux kernel's **`gpio-sim`** driver creates a simulated GPIO chip at boot with 8 lines:
- **Lines 0–3: outputs ("LEDs").** They are turned on and off from the web page.
- **Lines 4–7: inputs ("buttons").** "Presses" are simulated from the web page or a shell script.

A user-space daemon written in C (`gpioweb`) does the following:
1. Accesses the GPIO lines through the standard Linux GPIO character device API (**libgpiod**), exactly as it would on real hardware.
2. Runs a small **HTTP server** (sockets + POSIX threads) that serves a web page and a JSON REST API (`GET /api/gpio`, `POST /api/gpio/<line>`).
3. Watches the input lines for **edge events** in a separate thread. It logs every change to **syslog** and applies a simple rule: pressing button *N* toggles LED *N*.
4. Starts automatically at boot through an init script.

**Motivation:** controlling GPIOs remotely is the foundation of many embedded products, such as home automation, industrial I/O, and test fixtures. The application uses the real Linux GPIO API, so it would run unchanged on a Raspberry Pi or BeagleBone. The only change would be the GPIO chip name in a configuration file. Emulation lets the whole project be developed and demonstrated without buying hardware.

### Block diagram
```mermaid
flowchart LR
  subgraph Host["Host PC (Ubuntu)"]
    B[Web browser\nhttp://localhost:8080]
    T[Test script\ncurl]
  end
  subgraph QEMU["QEMU aarch64 'virt' machine (emulated hardware: Cortex-A53 CPU, virtio-net NIC, virtio-blk disk)"]
    subgraph Kernel["Linux kernel"]
      G[gpio-sim driver\nsimulated gpiochip: 4 outputs + 4 inputs]
      CD[GPIO char device\n/dev/gpiochipN]
    end
    subgraph User["User space (Buildroot rootfs)"]
      D[gpioweb daemon\nHTTP server + event thread]
      L[libgpiod]
      S[syslog]
      I[init script S99gpioweb]
    end
    G --> CD --> L --> D
    D --> S
    I -. starts .-> D
  end
  B -- HTTP via QEMU port forward 8080 --> D
  T -- HTTP --> D
```

## Target Build System
**Buildroot**, using a `BR2_EXTERNAL` tree (`base_external/`) with a custom defconfig, a kernel config fragment, and custom packages.

## Hardware Platform
The platform is the **QEMU `virt` machine, aarch64 (Cortex-A53)**. Buildroot supports it through `qemu_aarch64_virt_defconfig`.
- Buildroot board support: https://github.com/buildroot/buildroot/tree/master/board/qemu/aarch64-virt
- QEMU `virt` machine documentation: https://www.qemu.org/docs/master/system/arm/virt.html

GPIO hardware is emulated by the kernel `gpio-sim` driver (Linux 5.17 and later):
- https://docs.kernel.org/admin-guide/gpio/gpio-sim.html

## Open Source Projects Used
- [Buildroot](https://buildroot.org/) – build system (base platform).
- [QEMU](https://www.qemu.org/) – hardware emulation.
- [libgpiod](https://git.kernel.org/pub/scm/libs/libgpiod/libgpiod.git/about/) – user-space library and tools (`gpioget`, `gpioset`, `gpiomon`) for the Linux GPIO character device. It is available as a Buildroot package.
- [Linux kernel gpio-sim driver](https://docs.kernel.org/admin-guide/gpio/gpio-sim.html) – simulated GPIO chip, configured through configfs.

No other third-party projects will be used. The HTTP server and the web page will be written from scratch.

## Previous Assignment Content Used
**None.** I have not completed earlier course assignments, so no previous assignment code will be reused. The Buildroot external-tree structure will follow the layout described in the course material (the structure of the Buildroot/QEMU assignment), but it will be implemented from scratch in this repository.

## Previously Discussed Course Content
- **Buildroot:** external tree, defconfig, custom packages, rootfs overlay, and building for QEMU.
- **Cross-compilation and Makefiles:** `gpioweb` is cross-compiled through its Buildroot package.
- **Linux system programming:** file I/O, POSIX sockets (HTTP server), POSIX threads and mutexes (a client handler plus a GPIO event thread that share state), and signal handling for a clean shutdown on SIGINT/SIGTERM.
- **Daemons, init scripts, and syslog:** `gpioweb` daemonizes, is started by a BusyBox init script, and logs through syslog.
- **Debugging:** gdb/gdbserver and `strace` on the target.

## New Content (not covered in the course)
- **Linux GPIO subsystem and the character-device API (libgpiod v2):** requesting lines, setting and reading values, and monitoring edge events.
- **The `gpio-sim` driver and configfs:** creating a simulated GPIO chip at boot and simulating input changes through sysfs (`sim_gpioN/pull`).
- **Kernel configuration fragments in Buildroot:** enabling `CONFIG_GPIO_SIM`, `CONFIG_CONFIGFS_FS`, and `CONFIG_GPIO_CDEV`.
- **Basic HTTP/1.1 protocol and a REST/JSON API** implemented in C, plus a small HTML/JavaScript page that polls the API.
- **QEMU user networking port forwarding** (`hostfwd`) so the host browser can reach the target.
- **Automated host-side test script** (bash + curl) that exercises the API against the running QEMU image.

## Shared Material
This project is not shared with any other course. All of the work is implemented by me for this course.

## Source Code Organization
This is an individual project, so all code lives in a single repository:
- **Buildroot implementation and all source code:** https://github.com/durecrs/aeld-final-project
  - `buildroot/` – Buildroot as a git submodule
  - `base_external/` – external tree: defconfig, kernel config fragment, packages, rootfs overlay (init scripts)
  - `gpioweb/` – C source for the daemon and the static web page
  - `tests/` – host-side test scripts
  - `build.sh`, `runqemu.sh` – helper scripts
<- **Project board repository:** https://github.com/durecrs/aeld-final-project-board>
- **Project board:** https://github.com/users/durecrs/projects/1

## Team Project Members
Individual project: Daniel Ureña ([@durecrs](https://github.com/durecrs)). I am responsible for all roles: build system, kernel configuration, application, web UI, and testing.

## Schedule Page
See the [Schedule](Schedule) page.

