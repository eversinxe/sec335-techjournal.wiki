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