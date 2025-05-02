# Methods and Experiments for Social Engineering and Phishing in Champlain College

The technical end of the phishing attack would essentially work as follows: when scanned, our QR code will send the target to a malicious website built in apache2 httpd, which will run a script that collects as much non-identifying information as possible (device model, software version, IP, MAC, timestamp, location data, etc.) and saves it in the website where team members can access it. At the same time, the target will be redirected to the survey, which will keep them from suspecting anything. 

Team members will be able to access the backend of the website, where the relevant information will be stored using SQL. The relevant results of the survey (year, major), as well as which survey was filled out, will also be saved in a table. Team members will also make a web panel that will let the team view their results in a more reader-friendly format. Team members will use two VMs, one Ubuntu VM hosting the Apache server, and one Windows VM allowing us to securely access our website backend. 

More specific information about the project’s data will be collected, since team members will not be allowed to collect any PII or PCI. This would otherwise support an attack. Device model, software version, and MAC will be valid data to collect given these restrictions, and will iterate the group’s intention, proving the existence of the vulnerability. The year, major, location, and time they scanned the QR code will be useful metrics for the team members to determine which poster they scanned, and thus which posters appeal to which groups, and what factors might influence their decision to click (time of day, location, etc)

For our timeline, team members want to be collecting logs for at least two months. Ideally, this will be October-November, as team members will have everything working by the end of September. This may involve doing some work over the summer to prepare. 

As for the QR codes, team members will have a variety of them that will be targeted towards different buildings across campus. For example, a few that are dedicated to CCM would be scattered throughout CCM on its various floors/bulletin boards, and team members would have different ones for ITS, and scattered throughout Ireland. Team members would then use this variety of QR codes throughout campus buildings to show the frequency of hits in a given area, depending on the building and what kind of QR code it is (what kind of poster it’s attached to, ice cream survey, cybersecurity awareness, etc). The format for our naming convention would be as follows: (Floor#Type#Poster#Hits# Example, F1T3P1H=25). It shows the floor number that the poster is on, the type of poster being displayed, what number of the poster on the given floor, and the total number of hits it has gotten. The total number of hits would be dynamic and shown/updated through our website and heat map within the site, as the rest of the naming convention would be permanent. These QR codes would also be dependent on the type of poster they are being displayed on, and lead to different surveys based on the theme.

Our specific QR codes will be as follows:
- Survey to win free ice cream (disguised as a capstone survey or something similar)
- Cybersecurity Skills/Awareness Test
- Steam Gift Card Survey
- Subscribe to a (fake) activism newsletter
- Champlain College (Unofficial) Satisfaction Survey
- Game Tournament Interest Signup
- Entrepreneurship Newsletter
- Vent about Champlain Survey
- Interest for PAX/GDC Event Shuttle

Team members will be putting the posters in the following locations:
- Fireside Lounge Bulletin Board
- CCM each Floor Bulletin Board
- 1 on each floor in each dorm
- Ireland Each Floor
- Library all bulletin boards
- 1 each floor of Joyce
- Various bathrooms throughout the main campus
- Each floor of 194 St Paul
- Lakeside Commuter Lounge
- 1st floor of Miller Center
- Bulletin Boards throughout Perry Hall
- Door-to-door advertising at club events

Team members will be putting different posters near each other and around other posters to help them “blend in” better. This way this will incur less suspicion from potential targets, although it is possible that team members might try putting some posters up in spots on their own time to see whether the lack of competition boosts our “click rate.”

In addition to the website, team members will utilize a custom Discord bot to notify us when team members get hits on our QR codes. This bot would be run on one of our virtual machines allocated to us, and allow us to be notified while not logged into the virtual machines or actively viewing our web panel. It would give us updates in a similar format used for our naming convention, but in addition, it would give us a timestamp and update the number of hits for the given QR code. So in total, each team member would be sent the floor #, poster # type, poster #, total # of hits, as well as the date and timestamp. This would be shown in a feed for a channel on the Discord server that team members implement it into. The bot would be coded via Python and would be implemented to read newly added files that indicate new QR code scans within our Ubuntu server setup with Apache. This would allow for easy compatibility so team members can have both the web panel and Discord bot running off the same server and easily able to read new files created by scans.


