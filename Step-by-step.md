# Step: 1
Downloader man Microsoft server 2019 på en VM

# Step: 2
Installer både SQL Server Mangement Studio og SQL server express

# Step: 3
Så højreklikker man på net ikonet nede i højre hjørne og vælger “Open Network & Internet settings” og trykker på “Change adaper options” og højreklikker på sit Ethernet->Properties->Internet Protocol Version 4 (TCP/IPv4)->Properties->Use the following IP address, efter det skal man indtaste sine IP addresser ind.

# Step: 4
Nu skal firewall på slå fra og en regl skal laves, så først går man ind og søger Windows Defender Firewall->Turn Windows Defender Firewall on or off, og sætter man indstilingerne så de ser sådan ud 
[Turn on and off](https://imgur.com/a/CfLuubr)

# Step: 5
Efter du har gjodt det går du tilbage og trykker på Advanced settings->Inbound Rules->New Rule I højre side når man er inde på den vælger man Port->skriv 1433->Allow the connection->tillad alle->og giv den et navn der passer til denne rule såsom SQL SERVER ACCESS.
