**Configuring BGP**

1. Define router instance 
* router bgp "AS Number For Router"

2. Identify Peers
* neighbor "ip of peer" remote-as "as number for peer"

3. Example From Lab
* (config-router) network 10.10.52.0 mask 255.255.255.0
* 192.168.1.0/30 is in AS 1010
* 192.168.3.0/30 and 192.168.4.0/30 are in AS 2054