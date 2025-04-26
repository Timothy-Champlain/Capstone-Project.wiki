# Methods and Experiments for Social Engineering and Phishing in Champlain College

## Data Generation:
QR Codes throughout campus

Data when scanned:
- Timestamp
- Theme
- Location
- Surveys/Survey Graphics
- Disguised as other student work/events
- Contains QR Code
- Survey Questions
- Based on survey questions

![methodology graphic 1st draft](https://github.com/user-attachments/assets/1eeb6bc9-8926-4733-b17f-3ca774ce60c4)

## Locations:
- Fireside Lounge Bulletin Board
- CCM each Floor Bulletin Board
- 1 on each floor in each dorm
- Ireland Each Floor
- Library all bulletin boards
- 1 each floor of Joyce
- Various bathrooms throughout main campus
- Each floor of 194 St Paul
- Lakeside Commuter Lounge
- 1st floor of Miller Center
- Bulletin Boards throughout Perry Hall
- Door to Door advertising at club events
- Some locations can have multiple QR codes w/ different themes to have a “wider net”.

## Data Storage
- Timestamped files w/ Location/Hall?
- Survey data stored within files on storage server (ubuntu?)
- No personally identifiable info will be stored
- Automated discord bot that notifies us of hits
- number of hits per day
- Total hits
- Hits in each section

## Poster Theme ideas:
- Win Free Ice Cream Survey
- Cybersecurity Skill/Awareness Test
- Amazon/Steam Gift Card Survey
- Fake Activism Newsletter
- Champlain College (Unofficial) Satisfaction Survey
- Game Tournament Interest Signup
- Entrepreneurship Newsletter
- Vent about Champlain Survey
- Interest for PAX/GDC Event Shuttle

## Web Panel:
- Shows activity (Recent scans)
- Grand Total for scans
- Potential Heat Map of Champ showing hits (If multiple floors Floor#Poster#Hits#
Example, F1P1H=25)
- Most popular poster theme
- Least popular poster theme

## SERVER SETUP
- Server VM 1: Ubuntu Server
- Apache Host (Website/Web Panel)
- QR Scan Storage (Create files for each scan in folder)
- Discord Bot Server
- QR Scan storage should be on Ubuntu server so Apache Host can read these files and see that there have been recent hits and the total number. 
- This server would also run the discord bot (coded in python) that would alert us when we get hits through our QR codes/posters.
- Server VM 2: Windows Workstation
- Internet Connection
- Web Browser
- This workstation would be able to connect directly to our site (So others would be unable to outside of our VMs) and our web panel would be available to the browser of this workstation.
- We might have to purchase a domain as well.

Domain name ideas:
- phishphoodproject.com
- phishphoodgroup.com


- Purchase domain via namecheap or other domain registration site.
- Domain would provide outside access to our site with credentials.