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

# Step: 6
Nu åbener du SQL Server Mangement Studio og skriver dette ind [Insert ](https://imgur.com/a/RcunN5E)

# Step: 7
Så går du under Security->Logins og højreklikker på logins og vælger New Login, vælg et navn->SQL Server authentication, lav et password, fjern enforce password policy, og tryk OK.

# Step: 8
Find den user som du har lavet inde under Logins og højreklik på den og gå under Securables og tillad alle.

# Step: 9 
Efter skal du restarte din VM.

# Step: 10
Når du prøver at åbene SSMS vælg SQL Server authentication igen og skriv din IP ind i Server name “xxx.xxx.xxx.xxx, 1433” og skriv dit login og password nedenunder. Hvis dette virker så kan du også gøre det inde på din hostmaskine.