Docker

- a bit simialr to running your application in a virtual machine
- app will run in same environment so that you don't get inconsistencies in behaviour between computers
- of using someone else's project, there is no need to install all the dependencies and add-ons on your machine
- the code + dependencies for a project is wrapped up a container
- virtual machines are very resource-heavy on your computer
- containers reduce this resource-intensity by using your computer's kernel
- container = running instance of an image, an image is a running template for creating the running snapshot of the application
- the image has the application code all bundled up into a single file
- images are defined using a Dockerfile (a text file with a list of steps to create that image)

***

The Docker daemon binds to a Unix socket instead of a TCP port the Docker daemon

A container is launched by running an image. An image is an executable package that includes everything needed to run an application--the code, a runtime, libraries, environment variables, and configuration files.

Containerization is increasingly popular because containers are:

Flexible: Even the most complex applications can be containerized. Lightweight: Containers leverage and share the host kernel. Interchangeable: You can deploy updates and upgrades on-the-fly. Portable: You can build locally, deploy to the cloud, and run anywhere. Scalable: You can increase and automatically distribute container replicas. Stackable: You can stack services vertically and on-the-fly.

A container is a runtime instance of an image--what the image becomes in memory when executed (that is, an image with state, or a user process). You can see a list of your running containers with the command, docker ps, just as you would in Linux.

By contrast, a virtual machine (VM) runs a full-blown “guest” operating system with virtual access to host resources through a hypervisor. In general, VMs provide an environment with more resources than most applications need.

Containerization makes CI/CD seamless. For example:

applications have no system dependencies updates can be pushed to any part of a distributed application resource density can be optimized.
