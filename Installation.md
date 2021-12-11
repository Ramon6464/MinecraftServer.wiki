# Installing Windows Server 2019
Before I am able to run a Mimecraft server, the server OS needs to be installed. \
I am installing windows server 2019.

As mentioned in README.md, the server will be hosted on the Thomas More's Proxmox environment.

# Windows Server 2019
## Installing the OS
Windows server 2019 is being installed with default options, including a Desktop Experience \
![image](https://user-images.githubusercontent.com/83071509/145690575-33bf987f-5486-46e6-bc57-8bf1b3250f47.png)

Because I am installing the windows server on proxmox, I need to supply storage drivers during the installation wizard: \
![image](https://user-images.githubusercontent.com/83071509/145690646-556b29af-a937-4f27-ab0b-fe11c8195a40.png)

The virtual disk is now visible: \
![image](https://user-images.githubusercontent.com/83071509/145690600-ecd4e840-20c2-476f-a418-1ee5d80cb33a.png)

After the installation, I need to install the proxmox virtual network card driver: \
![image](https://user-images.githubusercontent.com/83071509/145690635-9cbff9eb-f416-4125-a05a-f2bf38a5de1c.png)

After this, the server can successfully connect to the network. \
As a first step, I am updating the Windows server with the latest windows updates.
<screenshot>
The server is now fully up to date.
<screenshot>

# Installing Minecraft prerequisites
Before running Minecraft, the server must meet the following prerequisites:
- Proper hardware sizing.
 - I had the option to select different VM sizes. I have select the VM with most CPUs.
- Installing Javascript:
 - 