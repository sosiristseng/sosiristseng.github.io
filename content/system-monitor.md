---
title: System monitors
tags:
  - linux
  - windows
created: 2026-12-26, 16:19:51
modified: 2026-12-29, 16:57:37
---

# System monitors

## Neohtop

[neohtop](https://github.com/Abdenasser/neohtop) is a MacOS-like monitoring tool for your system for Linux and Windows.

[Download from the project page](https://abdenasser.github.io/neohtop/).

## Mission center

[Mission center](https://gitlab.com/mission-center-devs/mission-center) is a Windows task manager-like monitoring tool for your CPU, Memory, Disk, Network and GPU usage.

**Install**

- [AppImage (x86_64)](https://gitlab.com/mission-center-devs/mission-center/-/jobs/10144675634/artifacts/raw/MissionCenter_v1.0.2-x86_64.AppImage)
- [snap](https://snapcraft.io/mission-center)

```sh
sudo snap install mission-center
```

## Btop

[btop](https://github.com/aristocratos/btop) is a resource monitor written in C++ that shows usage and stats for processor, memory, disks, network and processes.

**Install**

Ubuntu:

```sh
sudo apt install btop
```

Snap:

```sh
sudo snap install btop
sudo snap connect btop:removable-media
```

Usage:

```sh
btop
```

## Bottom

[bottom](https://github.com/ClementTsang/bottom) is a cross-platform graphical process and system monitor written in Rust.

See the [instructions](https://github.com/ClementTsang/bottom#installation) in the README.

```sh
sudo snap install bottom

# To allow the program to run as intended
sudo snap connect bottom:mount-observe
sudo snap connect bottom:hardware-observe
sudo snap connect bottom:system-observe
sudo snap connect bottom:process-control
```

Usage

```sh
btm
```

## Glances

[glances](https://github.com/nicolargo/glances) is a cross-platform advance system monitor for usage monitoring for CPU, RAM, Network, GPU, etc.

**Install and run**

The simplest way to run glances is via the `uv` Python package manager.

```sh
## Update every 1 second
uvx glances -T1
```

## nvtop

[nvtop](https://github.com/Syllo/nvtop) is a GPU process monitor for AMD, Intel and NVIDIA GPUs.

**Install**

```sh
sudo apt install nvtop
```

or

```sh
sudo snap install nvtop
# Add the capability to kill processes inside nvtop
sudo snap connect nvtop:process-control
# Add the capability to inspect GPU information (fan, PCIe, power, etc)
sudo snap connect nvtop:hardware-observe
# AMDGPU process list support (read /proc/<pid>)
sudo snap connect nvtop:system-observe
# Temporary workaround to get per-process GPU usage (read /proc/<pid>/fdinfo)
sudo snap connect nvtop:kubernetes-support
```

**Usage**

```sh
nvtop
```

## nvitop

[nvitop](https://github.com/XuehaiPan/nvitop) is an interactive NVIDIA-GPU process viewer.

**Install and run**

Using the `uv` Python package manager.

```sh
uvx nvitop
```
