# Lab Introduction
This lab will walk through installing ISS (Internet Information Services), an extensible web server created by Microsoft for use with the Windows NT family, on a Windows Server VM in VMWare Workstation. 
* With .iso files, you will need to create a New Virtual Machine
* This lab provided a .ova file, so I can go right to "open a virtual machine"
  -  Launch VM in VMWare Workstation after checking for Bridged Networking w/ 4G RAM

***
# Install IIS on Windows Server
Server Manager > Dashboard > Configure the local server > Add roles and features.
* Role-based or feature-based installation
* Select the name of the Windows server for destination (WIN-LCLTE83QANT, 192.168.229.131)
* Server Roles: Select **Web Server (IIS)** 
  - On the pop-up for feature dependencies, select **Include management tools** and **add features**
* Click Install - which will build a static-content web server.
