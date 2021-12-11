# Installing Windows Server 2019
Before I am able to run a Mimecraft server, the server OS needs to be installed. \
I am installing windows server 2019.

As mentioned in README.md, the server will be hosted on the Thomas More's Proxmox environment.

# Windows Server 2019
## Installing the OS
Windows server 2019 is being installed with default options, including a Desktop Experience \
Because I am installing the windows server on proxmox, I need to supply storage drivers during the installation wizard: \
<screenshot>
The virtual disk is now visible: \
<screenshot>
After the installation, I need to install the proxmox virtual network card driver: \
<screenshots!>
After this, the server can successfully connect to the network. \
As a first step, I am updating the Windows server with the latest windows updates.
<screenshot>
The server is now fully up to date.
<screenshot>

# Installing Minecraft prerequisites
Before running Minecraft, the server must meet the following prerequisites:
- Proper hardware sizing.
-- I had the option to select different VM sizes. I have select the VM with most CPUs.
- Installing Javascript:
-- 