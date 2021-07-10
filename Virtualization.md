The process of creating a virtual environment in a resource, to enable execution of services without interfering with other activities done by the resource.
An ability that allows you to share the physical instance of an application or resource with multiple users.
Virtualization is achieved by creating _logically isolated resources_ on servers, storage or network
# Features
* _Partitioning_: You can split a resource to support many applications and hardware.
* _Isolation_: Every virtual instance is segregated from one another as well as from the resource.
* _Encapsulation_: You can summarize a virtual instance as a single entity to easily identify the service it offers.


A **virtual server** is a virtual machine running on a server.
**Virtual Machine Monitor (aka) Hypervisor**, manages the virtual machine existing on a single host machine.
**Virtual infrastructure management component** runs on top of hypervisor, it deals with allocation of resources such as providing information for provisioning virtual infrastructure, support for defining operational rules.
**Virtualization Platform** is the software that runs on the physical server, used to create host VMs such as VMware vSphere, Citrix and XenServer.

Virtualization creates virtual hardware for the VM
* Serial/Parallel Ports USB Controller 
* Mouse
* Keyboard
* HBAs
* NICs
* SCSI/IDE Controllers
* Processor
* RAM
* Graphic Card
* Storage Drive
* Floppy/Optical Drives and Controller

Virtualization varies depending upon the resources you deal with:

1. Hardware Virtualization
> Hardware virtualization or server virtualization is the concept where you generally create a virtual machine on top of physical hardware. The hypervisor manages the virtual environment.

Types

* Full virtualization
> A technique in which user service requests are separated from physical hardware. The OS and the necessary software run on top of the virtual machine. The Guest OSs are unaware of virtualization.
> VMware Workstation, Virtual Box, and Hyper-V are few products that support full virtualization.
* Para virtualization
> Para-Virtualization is a technique that offers a software interface to the virtual machines. This interface will be similar but not identical to the underlying hardware-software interface. It is used to execute critical tasks in the host as against the virtual host.
> Guest OS recognizes the presence of the hypervisor and communicates directly with it.
> Xen, Oracle VM for X86 are some of few examples.
* Emulation virtualization
2. Software Virtualization
> Software or application virtualization encapsulates or abstracts the programs/applications from the underlying hardware on which it is executed.
> It enables applications to run in environments not suitable for the native application.
> It reduces system integration and administration costs as it helps to maintain a common software baseline across multiple computers.
3. Storage Virtualization
> A concept where multiple physical storages are grouped to appear as single storage is known as storage virtualization.
4. Desktop Virtualization
> A concept that stores the users desktop on a remote server allowing the user to access it from any device or any location is Desktop virtualization or client virtualization.