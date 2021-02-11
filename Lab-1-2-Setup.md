# Lab 1-2: Passive Recon Tools

**1. Select a different domain then you used in your lab and enumerate as much information as you can using publicly available information on the domain's IP addresses and other sub domains.  Do not use the champlain.edu domain.**

Use theharvester on Kali to perform a google search for your domain

Record the command line you used
Record a list or screenshot of hostnames and IP address discovered
Use dnsrecon on Kali to perform passive queries of the domain you selected (no brute force).

Report:

    # theHarvester -d warrenlib.org -1 400 -b google.com

![image](https://user-images.githubusercontent.com/45649109/107712873-21a19b00-6c98-11eb-9ad8-44c9b71391c7.png)

This command will search the domain for email accounts - it will work for the first 400 google results.


**2. Perform a "zone transfer" of the organization**

Record an IP address of a mail server at your organization.

    # dnsrecon -d warrenlib.org -a

This command executes the "zones" with IP addresses within this domain.


**3. Netcraft**

Netcraft provides internet security services for a large number of use cases, including cybercrime detection and disruption, application testing and PCI scanning.
 

**4. Installing Metagloo**

Metagoofil is a tool developed by Christian Martorella. It features the ability to search and extract metadata from local files or files located in a web page. This metadata can give us, the pentester, an insight to the persons, names and emails leaked to these public documents, that can be valuable for social engineering attacks.

    $ sudo apt-get install metagoofil
    $ sudo metagoofil -h

Metagoofil Usage

Metagoofil will search a domain (-d)  for public files of specified type (-t) and will download them to a specified directory (-o) for analysis.

To keep it simple for our lab, we will limit to just the first 10 files found (-l)
If in /home/student, make a directory to to store files

    $ mkdir metagoo_out

Then run a command like the following (but change to a domain you are testing):

    $ sudo metagoofil -d champlain.edu -t pdf -l 10 -o metagoo_out/

That should download the first 10 pdf’s found for that domain.

Can try -t docx as well


**6. Installing exiftool**

Metadata extraction with exiftool

ExifTool is a powerful open source tool for metadata extraction with support for several filetypes (including pdf and docx)

    $ sudo apt-get install exiftool

Now use exiftool with the files obtained from the target domain:

    $ cd to the metagoo_out directory (or wherever metagoofil saved the files

You can text exiftool against one of the file

    $ ~/metagoo_out$ sudo exiftool filename_of_a_file

You can also examine the metadata of all the files in the directory of a certain type with

    $ ~/metagoo_out$ sudo exiftool *.pdf|more


6. People Search - use Google and other public resources to gather information on important people within the organization - such as:

