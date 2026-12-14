<div align="center">

# Hi, I'm *tshell-2d6* 👋

[![My Website](https://img.shields.io/badge/-My_Website-115C0B?style=for-the-badge&logo&logoColor=115C0B&labelColor=202020)](https://www.trishell.com/)
[![LinkedIn](https://img.shields.io/badge/-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=115C0B)](https://www.linkedin.com/in/tristanshelley/)
[![Instagram](https://img.shields.io/badge/-Instagram-202020?style=for-the-badge&logo=instagram&logoColor=115C0B)](https://www.instagram.com/tshell_2d6/)
[![TikTok](https://img.shields.io/badge/-TikTok-D040DE?style=for-the-badge&logo=tiktok&logoColor=115C0B)](https://tiktok.com/@tshell_2d6) 
* Note: My website is not up yet but will be soon please see the [Website](https://github.com/tshell-2d6/Website) project for any updates on the status.
</div>

## Who am I?
Hello All, my name is Tristan, or tshell-2d6. I'm a tech hobbyist, an IT nerd, a dnd nerd, and not too bad of a cook. While I currently work in the Cust. Serv. Space, I am working towards a change and an opportunity to work in IT, with cyber as the ultimate goal. While I don't have a lot of professional experience, I have performed a few projects within my home lab for the purpose of learning, and gaining hands-on experience while performing common IT tasks, wtih many other labs currently in progress.      

This is a catalog of projects for elements that are running, or will run, within my lab. This includes documentation of how the tools were deployed, what machines they are running on, the lessons I learned during the process of performing the project, and my thoughts on the project overall. This will also include experiments and tactics used in Penetration Testing and OSINT Investigations. 

Here are some of the labs I've been working on as of late: 
<div align="center">
  
# Lab Configuration
In order to start the projects I've had in mind, I first have to setup and configure all of the hardware, software, and extra tools that will be utilized.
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
Consider github as my portfolio where I can share some of the work I've done of the last year or 2. The website will be a place for use to connect and share thoughts with each other. Deployed using cloudflare pages and Hugo static theme. It's where I can also share a bit more about me outside of the tech space. For a long time my lab work has been hidden, and this where I can discuss any progress and thoughts along the way.

The website will also be a blog where I post any thoughts I have on whatever I feel like. Most of the time it will be tech related, but there might be a few extras I throw in there just to change it up. As an already published blog author. I hope to build a community from this continue to grow my network within the field. 
<div align="center">

# Educational Practice Labs
This is where the fun begins. Now that the lab is configured, we can do some fun practices and experiments and learn how to take full advantage of the internet.  
</div>

## [Hacking labs](https://github.com/tshell-2d6/Hacking-lab) *(In Progress)*
This is the lab of breaking things and using the pieces, ethically, of course. Based on techniques described in Daniel G. Graham's [Ethical Hacking](https://a.co/d/07i43u6H) book, this is where I get play around within my VMs to hack a vulnerable server, and learn what tools to hack a server, and how to defend against them. 

All forms of hacking from Man-in-the-Middle attacks with ARPSpoof, to password cracking with Cewl. It covers a variety of attack methods and strategies to learn not only what hacking is, but how it can be performed. This for me is the most fun part of all my labs, as I get to experience the affect on 1 VM that came from another VM. 
## [OSINT](https://github.com/tshell-2d6/OSINT-Labs) *(In Progress)*
Open-Source Intelligence (OSINT) can be seen as the legal way of doing a background check on someone. This is the lab where we discover tools and techniques (both on a VM and on the web)of how we can find specific information on a person that is open to the public for all to see at any given time. 

Throughout all the labs, this one may seem as the most relatable with everyone. Like it or not, our information is out there online for anyone to see at any time. However, we don't really know how much is out there until we see it. This is the lab to find how much is out there, and tools to minimize it as much as possible.   
## [Bug Bounties](https://github.com/tshell-2d6/Bug-Bounties-and-CTFs) *(In Progress)*
One of my newer labs. Bug Bounties are a unique element because they combine the tactics of OSINT and Hacking, but it differs in one aspect. While hacking is involved within the process, bug bounty hunting solely focuses on the finding of bugs within websites and application. It is all involved with the web development of an organization's product and assets. This lab follows the process of what is required to become a reputable bug bounty hunter.  

This lab covers the tools and tactics used to become a bug bounty hunter, along with adding an element of web development as an add-on to the hacking lab. This is a lab that started as a theoretical idea, which has now become a reality. Though I'm still early in the process, it has become a big step forward on something that I though only was an idea.  


## Thanks for Stopping by!

If you have any questions or just want to reach out, DM on insta or send me an email at tristannshelley@gmail.com

<!--**tshell-2d6/tshell-2d6** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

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
