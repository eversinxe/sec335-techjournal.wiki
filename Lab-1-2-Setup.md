# Lab 1-2: Passive Recon Tools

1. Select a different domain then you used in your lab and enumerate as much information as you can using publicly available information on the domain's IP addresses and other sub domains.  Do not use the champlain.edu domain.

Use theharvester on Kali to perform a google search for your domain

Report:

Record the command line you used
Record a list or screenshot of hostnames and IP address discovered
Use dnsrecon on Kali to perform passive queries of the domain you selected (no brute force).

Report:

    # theHarvester -d warrenlib.org -1 400 -b google.com

This command will search the domain for email accounts - it will work for the first 400 google results

Are you able to perform a "zone transfer" of your organization - record what method you tried and the result
Record an IP address of a mail server at your organization.
4. Input a website associated with the organization into Netcraft.com's "what's that site running" search bar.  Access the "Site Report".

Report:

Document the findings from the "Site Technology" Section
 

5. Use the tool metagoofil  to enumerate documents on their primary public website

Using instructions (Steps 1-6) here (Links to an external site.)
Target your selected domain and see
For performance reasons, limit downloads to 15 files! (-n 15)
View the results.html file in the Kali Browser
Report:

Include a screenshot of metagoofil results
Document any interesting data in the results that might help further recon or scanning

6. People Search - use Google and other public resources to gather information on important people within the organization - such as:

