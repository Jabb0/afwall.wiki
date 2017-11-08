``Welcome to the afwall_enhanced wiki!
This version of afwall+ contains a whitelist/blacklist firewall mode per app.

Standard functionality (Normal AFWall+):
- Block or allow apps on blacklist/whitelist basis

Enhanced functionality (This project):
- Additionally set ips/domains as whitelist or blacklist per allready allowed app

Note: If an app is blocked in general this feature is ignored. If a app is allowed the feature restricts the internet access further by IP/Domain and port

Features to implement:
- Whitelist
- Blacklist
- Block per IP in the overview of the app
- Block per port or for all ports/range
- Use blocks per DNS to allow blocking by domain
- Implement Popup to allow access on first use
- Use temporary rules to allow access once

Note: "specific chain" needs to be adjusted. Not researched yet.

Blacklist mode (ip):
For every ip insert:
`iptables -A "specific chain" -d IP_TO_BLOCK --dport PORT_TO_BLOCK -m owner --uid-owner APP_USER_ID -j afwall-reject`
NO GENERAL RULE

Whitelist mode (ip):
`iptables -A "specific chain" -d IP_TO_ALLOW --dport PORT_TO_ALLOW -m owner --uid-owner APP_USER_ID -j RETURN`
AND AS GENERAL RULE to block not whitelisted traffic
`iptables -A "specific chain" -m owner --uid-owner APP_USER_ID -j afwall-reject`


