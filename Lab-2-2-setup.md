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


### 2. Read the NMAP Man Page (man nmap) and figure out how to use the -iL switch.
  
From the results of Step 1 - make a list of live targets on the 192.168.4.240/28 network that can be used with the -iL command

This command is used if multiple hosts are needed to be scanned and all the host details are written in a file. 

Create a text file called "nmap.txt" and define all the IP addresses or hostname of the server that need to be scanned. 

    # localhost
    # champlain.edu
    # 192.168.4.240/28



