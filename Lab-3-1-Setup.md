# Lab 3-1: NMAP Script Engine - Vulnerability Scanning- Class Activity

This is an independent activity/lab

The vulnerability scanning labs will require the use of 2 target servers and the Kali  VM, all in host-only mode.

- Target 1: user: sec335admin  pass: sec335test

- Target 2: user:root   pass: sec335test

 
1. BEFORE launching these VMs ... Set up the three VM's to run - Using Host-Only Networking (VMNET1)

On Target 2- from command line run

    $ startx  

Then use the menus to start additional services

2. Review the NSE Script options at https://nmap.org/book/nse-usage.html (Links to an external site.)
Take a look at "Categories" and how to run specific category commands
Which categories do you think will be useful for the Vulnerability testing phase

3. Run nmap against your two target servers using script category scans.  Make sure to run scans that are efficient and will complete in a reasonable time -  and accomplish the goals of the vulnerability scanning stage.

Nmap scripts used:

    $ sudo nmap --script auth 192.168.183.128

This scripts deals with authentication credentials on the target system.
The script shows which ports are open as well as what the default account is, as seen below in the screenshot.
![image](https://user-images.githubusercontent.com/45649109/108437666-c897b100-721b-11eb-9f56-10839153326f.png)

    $ sudo nmap --script fuzzer 192.168.183.128

This script sends the server software that has randomized fields in each of the packets sent. This script can be useful in finding undiscovered bugs within the software. The result of the scan responds back with ports that are open. 
![image](https://user-images.githubusercontent.com/45649109/108439663-b750a380-721f-11eb-9ea5-6c07c4086288.png)

    $ sudo nmap --script discovery 192.168.183.128

This script aims to discover more about the network. The script does this by querying public registries, SNMP-enabled devices, and directory services. It shows the MAC address of all the interfaces the server is connected to. 
![image](https://user-images.githubusercontent.com/45649109/108440705-a1dc7900-7221-11eb-86c9-ee4fe0f100d3.png)

