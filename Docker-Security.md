Ref: https://docs.docker.com/engine/security/security/

There are four major areas to consider when reviewing Docker security:

* the intrinsic security of the kernel and its support for namespaces and cgroups;
* the attack surface of the Docker daemon itself;
* loopholes in the container configuration profile, either by default, or when customized by users.
* the “hardening” security features of the kernel and how they interact with containers.


Kernel:

Docker Security
By default Docker drops all capabilities except those needed, a whitelist instead of a blacklist approach

