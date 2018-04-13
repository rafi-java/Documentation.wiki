# Linux Containers 

* It is a Linux operating system level virtualization method for running multiple isolated Linux systems on a single host. Namespaces and cgroups make it possible.

* Linux containers are self-contained execution environments—with their own, isolated CPU, memory, block I/O, and network resources that share the kernel of the host operating system. The result is something that feels like a virtual machine, but sheds all the weight and startup overhead of a guest operating system.

* Containers decouple applications from operating systems, which means that users can have a clean and minimal Linux operating system and run everything else in one or more isolated container.

* Because the operating system is abstracted away from containers, you can move a container across any Linux server that supports the container runtime environment.

Linux containers are Like FreeBSD Jails and Solaris Zones

# Infrastructure for container projects

linuxcontainers.org is the umbrella project behind LXC, LXD and LXCFS.

The goal is to offer a distro and vendor neutral environment for the development of Linux container technologies.

Our main focus is system containers. That is, containers which offer an environment as close as possible as the one you'd get from a VM but without the overhead that comes with running a separate kernel and simulating all the hardware.

Ref: https://linuxcontainers.org/

## LXC
LXC is the well known set of tools, templates, library and language bindings. It's pretty low level, very flexible and covers just about every containment feature supported by the upstream kernel.
LXC is production ready with LXC 1.0 getting 5 years of security updates and bugfixes (until April 2019).

## LXD
LXD is the new LXC experience. It offers a completely fresh and intuitive user experience with a single command line tool to manage your containers. Containers can be managed over the network in a transparent way through a REST API. It also works with large scale deployments by integrating with OpenStack.

## LXCFS
Userspace (FUSE) filesystem offering two main things:
Overlay files for cpuinfo, meminfo, stat and uptime.
A cgroupfs compatible tree allowing unprivileged writes.
It's designed to workaround the shortcomings of procfs, sysfs and cgroupfs by exporting files which match what a system container user would expect.

## Containers Vs Virtual Machines

In a large-scale system, running VMs would mean you are probably running many duplicate instances of the same OS and many redundant boot volumes. Because containers are more streamlined and lightweight compared to VMs, you may be able to run six to eight times as many containers as VMs on the same hardware.

![VM/Containers](https://images.idgesg.net/images/article/2017/06/virtualmachines-vs-containers-100727624-large.jpg)

Docker Vs Linux Containers
Ref: https://www.infoworld.com/article/3204171/linux/what-is-docker-linux-containers-explained.html

## Container Operating Systems
Container operating systems: Alpine Linux, CoreOS Container Linux, RancherOS, Red Hat Project Atomic, and VMware Photon OS

## Container Internals  - Linux cgroups & namespaces
The Linux kernel features that create the walls between containers and other processes running on the host. 
Namespaces deal with resource isolation for a single process, while cgroups manage resources for a group of processes.

Linux namespaces, originally developed by IBM, wrap a set of system resources and present them to a process to make it look like they are dedicated to that process.

Linux cgroups, originally developed by Google, govern the isolation and usage of system resources, such as CPU and memory, for a group of processes. For example, if you have an application that takes up a lot of CPU cycles and memory, such as a scientific computing application, you can put the application in a cgroup to limit its CPU and memory usage.
