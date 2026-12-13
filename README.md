<div align="center">

# Hi, I'm *tshell-2d6* 👋

[![My Website](https://img.shields.io/badge/-My_Website-115C0B?style=for-the-badge&logo&logoColor=115C0B&labelColor=202020)](https://www.trishell.com/)
[![LinkedIn](https://img.shields.io/badge/-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=115C0B)](https://www.linkedin.com/in/tristanshelley/)
[![Instagram](https://img.shields.io/badge/-Instagram-202020?style=for-the-badge&logo=instagram&logoColor=115C0B)](https://www.instagram.com/tshell_2d6/)
* Note: My website is not up yet but will be soon please see the [Website](https://github.com/tshell-2d6/Website) project for any updates on the status.
</div>

## Who am I?
Hello All, my name is Tristan, or tshell-2d6. Another name for me (my online persona) is *L0k!*. I'm a tech enthusiast and IT nerd. While I currently work in the Cust. Serv. Space, I am working towards a change and an opportunity to work in IT, with cyber as the ultimate goal. While I don't have a lot of professional experience, I do projects within my home lab for the purpose of learning, and gaining hands-on experience while performing common IT tasks.      

This is a catalog of projects for elements that are running, or will run, within my lab. This includes documentation of how the tools were deployed, what machines they are running on, my thoughts on the project, and the lessons learned during the process of performing the project. This will also include experiments and tactics used in Penetration Testing and OSINT Investigations. 

Here are some of the labs I've been working on as of late: 
<div align="center">
  
# Lab Config
In order to start the main lab, first came the setup and config of the hardware and software utilized within the lab.
</div>

## [Homelab](https://github.com/tshell-2d6/Homelab-setup)
The lab is where everything happens. Where all the devices become intertwined with each other to become a set of networks. The layout of the lab is made up of a firewall behind Windows and Linux clients, with my entertainment center segmented on a different VLAN. 

This lab is what I call my digital playground. It's where experiments and tests can be performed, while also completing my routine office work. It's a safe place to break something, and learn how to fix it. All while being done within a controlled environment.

## [Virtualization](https://github.com/tshell-2d6/Virtualization-lab) 
While I have my main machines for everyday work, Virtual Machines (VMs) are a must to perform techniques and use tools within an isolated environment. Both the Windows and Parrot clients within the network have [VirtualBox](https://www.virtualbox.org/), a Type II Hypervisor, running with multiple VMs installed, where I can practice hacking, OSINT, and professional tools like those used within a corporate environment.

Apart from VirtualBox, within the network is a laptop running ProxMox VE, A Type I Hypervisor. This system is used for a similar purposes of the VirtualBox clients, but to run more containers for different services rather than full VMs. Along side the containers is another Windows 11 VM serving as a client to use within AD DS, and for OSINT practices within a separate, clean environment.   

## [SIEM Interface](https://github.com/tshell-2d6/wazuh-suricata-wiki)
While the ParrotOS client is more of an educational testing machine it is running a service for the lab: A Wazuh Security Information and Event Management (SIEM) dashboard, with a Suricata Intrusion Detection/Prevention System (IDS/IPS). This works with agents that are installed on my Windows and Raspberry Pi clients, and my Linux host. 

Wazuh allows me to see both network traffic and system traffic of what services are performed on all connected devices, and alert me if anything unusual occurs on one of the machines. SIEMs are a crucial part of cyber security as they allow admins to view, report, and document an incident or event when it happens, and explain the root cause of it all. While most cost $$$ to use, Wazuh is free and open-source.

## [Pi-hole Ad Blocker](https://github.com/tshell-2d6/pihole-dns-sinkhole)
Pi-hole is a service you can use to replace your automatic DNS config. It's a self-hostable server that can block ads and whatever else you want it to. It's being hosted on my Raspberry Pi 5, and is configured as the DNS on all my devices. The best part is I can see how much is being blocked within the Pi-hole Graphical User Interface (GUI). This allows me to have more control over what I can access, and what I don't want to access on my devices within my network. 

Pi-hole was actually the main reason I purchased a Raspberry Pi, and one of my very first projects I performed within the lab. Not to mention it didn't take long to prep and and deploy. Now, Pi-hole doesn't actually need a Raspberry Pi computer to use, but it does make things easier as we perform more projects.

## [Active Directory Domain Services (AD DS)](https://github.com/tshell-2d6/Active-Directory-Domain-Services)
Users, groups, devices, passwords, and more. A server that controls the whole network. Used mostly in enterprise environments to implement a form of environmental control over Windows domains. This lab describes the process of downloading and configuring users, devices and groups within AD DS on a Windows Server 2022 VM.

While Windows Server is a paid application, there is a trial version available that is free for 6 months. Once registered, you have complete access to Windows Server where AD DS can be installed. 
## [Website](https://github.com/tshell-2d6/Website) *(In Progress)*

<div align="center">

# Educational Practice Labs
This is where the fun begins. Now that the lab is configured, we can do some fun practices and experiments and learn how to take full advantage of the internet.  
</div>

## [Hacking labs](https://github.com/tshell-2d6/Hacking-lab) *(In Progress)*
This is the lab of breaking things and using the pieces, ethically, of course. Based on real techniques described in Daniel G. Graham's book, 
## [OSINT](https://github.com/tshell-2d6/OSINT-Labs) *(In Progress)*
## [Bug Bounties](https://github.com/tshell-2d6/Bug-Bounties-and-CTFs) *(In Progress)*

<!--
**tshell-2d6/tshell-2d6** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
