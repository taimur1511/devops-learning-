# Docker 

Docker allows you to build, package and run applications inside containers. This includes application code, libraries and dependencies, config files and required software.  

A container is an isolated environment where an application runs along with everything it needs.  

## Containers vs. Virtual Machine

A VM allows multiple operating systems to run on a single physical machine.  

It has its own: 
- Operating system (e.g. Linux or Windows)
- CPU and memory allocation
- Storage
- Applications and dependencies
VMs use something called a hypervisor, which allows multiple virtual machines to run on one physical machine.

Containers are a more efficient and light weight way to isolate applications. They share the host operating system but instead of using a hypervisor they run on the Docker engine.    

They: 
- Share the host operating system's kernel
- Have their own isolated environment
- Package applications with their dependencies
- Use fewer resources than traditional VMs in many cases

