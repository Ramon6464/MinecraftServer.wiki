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
![image](https://user-images.githubusercontent.com/83071509/145690667-e27f4096-2664-4bc5-9bd8-25af8fe81e5e.png)
![image](https://user-images.githubusercontent.com/83071509/145690681-b2714f36-e7bc-4184-a7bc-106f35b92527.png)

After this, the server can successfully connect to the network.

As a first step, I am updating the Windows server with the latest windows updates.
![image](https://user-images.githubusercontent.com/83071509/145690694-f825714f-2ab8-486c-9dd7-02e54468d467.png)

The server is now fully up to date.
![image](https://user-images.githubusercontent.com/83071509/145690702-3c355a09-f5ec-43d9-9ee9-c72494e1b4bd.png)

# Installing Minecraft prerequisites
Before running Minecraft, the server must meet the following prerequisites:
* Proper hardware sizing.
** I had the option to select different VM sizes. I have select the VM with most CPUs.
* Installing Javascript:
** TEST 