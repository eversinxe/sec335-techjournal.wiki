# Lab 4-1: Password-Guessing 

### I. Wordlists and Dictionaries

Password-guessing tools use wordlists/dictionaries to test combinations of usernames and passwords. Many files are available to download but crawling websites is a useful way to gather words/usernames that may be uniquely associated with a particular organization.

**cewl: Custom Wordlist Generator** - Included in Kali. Crawls websites and creates a custom wordlist

- Read the man page for cewl

- Use cewl to create a custom wordlist for the faculty bio pages of Devin Paden, Duane Dunston, Adam Goldstein, Joe Eastman from 192.168.4.243/bios

- We will be paring down the list in the interest of scan times - so:

    - pay attention to unique/interesting words
    - passwords will come from Proper Nouns on the bio pages
    - Only use 4-5 words (more than 5 will cause issues)
    - Create a separate wordlist for each faculty member
    - Capitalization matters - it should match what is on the webpage

Command I used:

    $ cewl -m 5 -w wordlist.txt -d 0 -v http://192.168.4.243/bios/

- Prune the list so it is just the words you need (Paden, Eastman, etc)


###II. Wordlist Mangling

rsmangler: Included in Kali - it is a tool that takes wordlists and "mangles" them: leet speak, add numbers, years, mix case, special characters...

- Read the man page for rsmangler: Note that switches disable certain "mangles"
- Select the 4-5 most unique words for each of the faculty (so, create 4 lists total)
- Run rsmangler on each list - in the interest of time
    - password sizes will range from 9-12 characters (use min/max)
- Ideally, you should have a list under 1,500 entries
    - The linux "wc" command (aka word count) can show you how many lines are in a file
    - e.g. wc -l MangledList.txt will show you the number of lines

Command Used: 

    $ rsmangler -m 9 -x 12 -f wordlist.txt -o mangled.txt

### III. Password Guessing

Target Server: 192.168.4.246

Kali has multiple tools to script password guessing logins

- Read the man pages of medusa, ncrack, and hydra
- The usernames for our test case will be the official Champlain login format for faculty (note: different than students)
- Start with one of the faculty member output lists from rsmangler to try and guess passwords on the target server.
- Document the commands you run and results.
- Repeat to get at least 3 out of 4 (all 4 is a bonus)!
- Login with credentials to http://192.168.4.246

**Medusa**

    $ medusa -h <target> -u <user> -P password.list -M http

- -h specifies the target host
- -u specifies the target user (can use -U to specify a list of target users)
- -P specifies a list of passwords to test for the user
- -M specifies the module to use for testing

![image](https://user-images.githubusercontent.com/45649109/109240212-16c12d00-77a5-11eb-9c35-b9bde1dd1fe8.png)

**Ncrack**

    $ ncrack <target>:<port> --user <user> -P password.list

![image](https://user-images.githubusercontent.com/45649109/109240340-51c36080-77a5-11eb-80a5-5e857614137e.png)

