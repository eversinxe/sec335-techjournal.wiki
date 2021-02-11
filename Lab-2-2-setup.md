# Lab 2-2 NMAP timing and port options

**Boot into kali vm and make sure nmap is installed.**


### 1. Using nmap make a list of live hosts on the 192.168.4.240/28 network.  The goal is to get 7. Try different types of scans.
Some Hints for researching NMAP parameters:

Some of the servers may be blocking ICMP pings (there is a nmap switch that can help!)

We are on a fast network - so the speed of scan can be insane!

If ICMP is blocked, you will need to use a FAST scan of ports

Just because NMAP says it is up, it might not be.  You should see at least one Open TCP port to be sure

Space Bar - will show you status as scan is running

The commands used:

    $ nmap 192.168.4.240/28
    $ nmap --open 192.168.4.240/28 (showed the tcp ports that are open)
    $ nmap -F 192.168.4.240/28 (fast scan)


### 2. Read the NMAP Man Page (man nmap) and figure out how to use the -iL switch.
  
From the results of Step 1 - make a list of live targets on the 192.168.4.240/28 network that can be used with the -iL command

This command is used if multiple hosts are needed to be scanned and all the host details are written in a file. 

Create a text file called "nmap.txt" and define all the IP addresses or hostname of the server that need to be scanned. 

    # localhost
    # champlain.edu
    # 192.168.4.240/28
![image](https://user-images.githubusercontent.com/45649109/107705618-01b8aa00-6c8d-11eb-9fb3-37f576df2e17.png)


### 3. Run a TCP SYN Scan against that target list that only tests for TCP port 80.  

    $ nmap 192.168.4.240/28 80

This command scans for ports specifically that are open on port 80. 


### 4. Try running a OS detection scan against a few (2 or 3)  servers. (Remember: review class notes/slides to get the parameter switches to limit the OS scan as it will speed up the scan)

    $ nmap -T4 -A 192.168.4.240/28

The -A tells nmap to perform OS checking and version checking. The -T4 is for the speed template, these templates are what tells nmap how quickly to perform the scan. The speed template ranges from 0 for slow and stealthy to 5 for fast and obvious.

Results:

![image](https://user-images.githubusercontent.com/45649109/107705907-7ee41f00-6c8d-11eb-9b9c-b0173cd4291f.png)


### 5. Try and run a more comprehensive port scan against the IP's you uncovered (NOTE: In the interest of speeding up scans, there are no listening ports higher than 10,000 on the systems)  

    $ nmap -p 1- 192.168.4.240/28

This scans all the ports (-p) 
The 1- means it scans all ports greater than 1. 

![image](https://user-images.githubusercontent.com/45649109/107711418-9d4e1880-6c95-11eb-802f-402105ff407d.png)

The above screenshot shows the scan in execution and what ports where found.


### Post: Run nmap using the -p and -sV switches to see if you can identify the service running on those ports (should find 2 or 3). Post your findings. 

Try and run a more comprehensive port scan against the IP's you uncovered (NOTE: In the interest of speeding up scans, there are no listening ports higher than 10,000 on the systems)  

    # nmap -sV -p 1- 192.168.4.240/28

Heartbleed detection is one of the available SSL scripts. It will detect the presence of the well known Heartbleed vulnerability in SSL services. Specify alternative ports to test SSL on mail and other protocols

![image](https://user-images.githubusercontent.com/45649109/107714182-c9b86380-6c9a-11eb-954b-130105afc3aa.png)








