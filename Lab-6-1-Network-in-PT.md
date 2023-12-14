6-1


**Setting NAT Interfaces**
1. Interfaces on routers must be configured to have an Inside interface and an Outside interface
2. To define select the interface like "interface fastEthernet 0/0"
3. the define inside or outside "Ip nat inside" / "IP nat outside"
4. Then you must create a static rule "ip nat inside source static "ip of inside" "ip of destination"