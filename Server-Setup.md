# Server Setup

## Server VM 1: Ubuntu Server

* Apache Host (Website/Web Panel)
* QR Scan Storage (Create files for each scan in folder)
* Discord Bot Server

QR Scan storage should be on Ubuntu server so Apache Host can read these files and see that there have been recent hits and the total number. 

This server would also run the discord bot (coded in python) that would alert us when we get hits through our QR codes/posters.

Discord bot would notify us of:
* Number of hits per day
* Total hits
* Hits in each section

## Server VM 2: Windows Workstation

* Internet Connection
* Web Browser

This workstation would be able to connect directly to our site (So others would be unable to outside of our VMs) and our web panel would be available to the browser of this workstation.

## Misc
* Purchase domain via namecheap or other domain registration site.
* Domain would provide outside access to our site with credentials.
