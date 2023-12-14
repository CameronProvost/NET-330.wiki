*** Enter User EXEC Mode:**

Type enable to enter privileged EXEC mode.
You'll see the prompt change from > to #, indicating you are in privileged EXEC mode.


* Enter Global Configuration Mode:

Type configure terminal or conf t to enter global configuration mode.
The prompt will change to (config)# indicating you are in global configuration mode.


*** Creating VLANs on a Switch:**
Enter Global Configuration Mode:

Type configure terminal to enter global configuration mode.

Create VLANs:

Type vlan <vlan_id> to create a VLAN.

Exit Configuration Mode:

Type exit to exit VLAN configuration mode.

Verify VLAN Configuration:

Type show vlan to check the VLANs you've created.

*** Setting Access and Trunk Ports on a Switch:**
Enter Interface Configuration Mode:

Type interface <interface_type> <interface_number> to enter interface configuration mode.

Set as Access Port:

Type switchport mode access to set the port as an access port.

Set VLAN for Access Port:

Type switchport access vlan <vlan_id> to assign the VLAN for the access port.

Set as Trunk Port:

Type switchport mode trunk to set the port as a trunk port.

Specify Allowed VLANs for Trunk Port:

Type switchport trunk allowed vlan <vlan_list> to specify the allowed VLANs on the trunk.

***Configure Interfaces in Ranges:**
Enter Global Configuration Mode:

Type configure terminal to enter global configuration mode.
Enter Interface Range Configuration Mode:

Type interface range <interface_type> <start>-<end> to enter interface range configuration mode.
Configure Parameters for Range:

Apply configuration commands (e.g., switchport mode access, switchport access vlan <vlan_id>) for the specified range.
Exit Interface Range Configuration Mode:

Type exit to exit the interface range configuration mode.
Verify Configuration:

Use appropriate commands (show interfaces status, show interfaces <interface_type> <interface_number>) to verify the configuration.
Understanding the prompt changes and using the show commands will help you identify the mode you are in and verify your configurations.