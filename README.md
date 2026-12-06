# 4.Execution_of_NetworkCommands
## AIM :Use of Network commands in Real Time environment
## Software : Command Prompt And Network Protocol Analyzer
## Procedure: To do this EXPERIMENT- follows these steps:
<BR>
In this EXPERIMENT- students have to understand basic networking commands e.g cpdump, netstat, ifconfig, nslookup ,traceroute and also Capture ping and traceroute PDUs using a network protocol analyzer 
<BR>
All commands related to Network configuration which includes how to switch to privilege mode
<BR>
and normal mode and how to configure router interface and how to save this configuration to
<BR>
flash memory or permanent memory.
<BR>
This commands includes
<BR>
• Configuring the Router commands
<BR>
• General Commands to configure network
<BR>
• Privileged Mode commands of a router 
<BR>
• Router Processes & Statistics
<BR>
• IP Commands
<BR>
• Other IP Commands e.g. show ip route etc.
<BR>

## Output
```
Microsoft Windows [Version 10.0.26200.9711]
(c) Microsoft Corporation. All rights reserved.

**1.ipconfig**
C:\Users\acer&gt;ipconfig
Windows IP Configuration
Wireless LAN adapter Local Area Connection* 1:
 Media State . . . . . . . . . . . : Media disconnected
 Connection-specific DNS Suffix . :
Wireless LAN adapter Local Area Connection* 2:
 Media State . . . . . . . . . . . : Media disconnected
 Connection-specific DNS Suffix . :
Wireless LAN adapter Wi-Fi:
 Connection-specific DNS Suffix . :
 IPv6 Address. . . . . . . . . . . : 2405:201:e006:b044:eaca:2d23:92b4:4ee9
 Temporary IPv6 Address. . . . . . : 2405:201:e006:b044:d036:7e53:4c84:d865
 Link-local IPv6 Address . . . . . : fe80::6e94:b473:4900:4676%15
 IPv4 Address. . . . . . . . . . . : 192.168.29.57
 Subnet Mask . . . . . . . . . . . : 255.255.255.0
 Default Gateway . . . . . . . . . : fe80::ae10:7ff:fe97:e66b%15
 192.168.29.1
Ethernet adapter Bluetooth Network Connection:
 Media State . . . . . . . . . . . : Media disconnected
 Connection-specific DNS Suffix . :
Ethernet adapter Ethernet:
 Media State . . . . . . . . . . . : Media disconnected
 Connection-specific DNS Suffix . :

**2.tracert**
C:\Users\acer&gt;tracert lms2.ai.saveetha.in
Tracing route to s1.saveetha.in [2403:8600:c090:42:f000::1122]
over a maximum of 30 hops:
 1 2 ms 2 ms 1 ms 2405:201:e006:b044:ae10:7ff:fe97:e66b
 2 * * * Request timed out.
 3 18 ms * * 2405:203:400:100:172:31:0:209
 4 * * * Request timed out.
 5 14 ms 6 ms 5 ms 2405:200:80c:3168:61::6
 6 * * * Request timed out.
 7 7 ms 10 ms 9 ms 2405:200:801:900::1296
 8 * * * Request timed out.
 9 * * * Request timed out.
 10 * * * Request timed out.
 11 * * * Request timed out.
 12 12 ms 6 ms 5 ms 2403:0:22d::1a2
 13 * * * Request timed out.
 14 15 ms 8 ms 10 ms 2403:8600:c0a0::212
 15 9 ms 10 ms 15 ms 2403:8600:c090:42:f000::1122
Trace complete.

**3.nslookup**
C:\Users\acer&gt;nslookup google.com
Server: reliance.reliance
Address: 2405:201:e006:b044::c0a8:1d01
Non-authoritative answer:
Name: google.com
Addresses: 2404:6800:4007:83d::200e
 192.178.158.113
 192.178.158.138
 192.178.158.100
 192.178.158.101
 192.178.158.102
 192.178.158.139

**4.netstat**
C:\Users\acer&gt;netstat
Active Connections
 Proto Local Address Foreign Address State
 TCP 127.0.0.1:5141 Dhivya:65506 ESTABLISHED
 TCP 127.0.0.1:46935 Dhivya:56147 ESTABLISHED
 TCP 127.0.0.1:46936 Dhivya:49685 ESTABLISHED
 TCP 127.0.0.1:46937 Dhivya:49686 ESTABLISHED
 TCP 127.0.0.1:49669 Dhivya:49670 ESTABLISHED
 TCP 127.0.0.1:49670 Dhivya:49669 ESTABLISHED
 TCP 127.0.0.1:49676 Dhivya:49677 ESTABLISHED
 TCP 127.0.0.1:49677 Dhivya:49676 ESTABLISHED
 TCP 127.0.0.1:49678 Dhivya:49679 ESTABLISHED
 TCP 127.0.0.1:49679 Dhivya:49678 ESTABLISHED
 TCP 127.0.0.1:49681 Dhivya:49682 ESTABLISHED
 TCP 127.0.0.1:49682 Dhivya:49681 ESTABLISHED
 TCP 127.0.0.1:49683 Dhivya:49684 ESTABLISHED
 TCP 127.0.0.1:49684 Dhivya:49683 ESTABLISHED
 TCP 127.0.0.1:49685 Dhivya:46936 ESTABLISHED
 TCP 127.0.0.1:49686 Dhivya:46937 ESTABLISHED
 TCP 127.0.0.1:49690 Dhivya:49691 ESTABLISHED
 TCP 127.0.0.1:49691 Dhivya:49690 ESTABLISHED
 TCP 127.0.0.1:50982 Dhivya:58995 ESTABLISHED
 TCP 127.0.0.1:53106 Dhivya:58995 ESTABLISHED
 TCP 127.0.0.1:54866 Dhivya:58995 ESTABLISHED
 TCP 127.0.0.1:56141 Dhivya:56144 ESTABLISHED
 TCP 127.0.0.1:56142 Dhivya:56143 ESTABLISHED
 TCP 127.0.0.1:56143 Dhivya:56142 ESTABLISHED
 TCP 127.0.0.1:56144 Dhivya:56141 ESTABLISHED
 TCP 127.0.0.1:56145 Dhivya:56146 ESTABLISHED
 TCP 127.0.0.1:56146 Dhivya:56145 ESTABLISHED
 TCP 127.0.0.1:56147 Dhivya:46935 ESTABLISHED
 TCP 127.0.0.1:58995 Dhivya:50982 ESTABLISHED
 TCP 127.0.0.1:58995 Dhivya:53106 ESTABLISHED
 TCP 127.0.0.1:58995 Dhivya:54866 ESTABLISHED
 TCP 127.0.0.1:65506 Dhivya:5141 ESTABLISHED
 TCP 192.168.29.57:50093 20.184.175.14:https TIME_WAIT
 TCP 192.168.29.57:50220 172.217.112.4:https TIME_WAIT
 TCP 192.168.29.57:52500 172.64.155.209:https ESTABLISHED
 TCP 192.168.29.57:52766 20.42.65.88:https TIME_WAIT
 TCP 192.168.29.57:52790 server-18-161-216-23:https ESTABLISHED
 TCP 192.168.29.57:53853 104.18.39.21:https ESTABLISHED
 TCP 192.168.29.57:54320 edge-dgw-shv-02-del3:https ESTABLISHED
 TCP 192.168.29.57:55504 server-99-86-182-126:https ESTABLISHED
 TCP 192.168.29.57:57120 lcbomp-in-f188:5228 ESTABLISHED
 TCP 192.168.29.57:57420 a184-84-233-10:http TIME_WAIT
 TCP 192.168.29.57:57515 216.150.1.65:https ESTABLISHED
 TCP 192.168.29.57:58013 20.42.179.204:https TIME_WAIT
 TCP 192.168.29.57:60748 172.188.155.25:https ESTABLISHED
 TCP 192.168.29.57:61962 lcdelw-in-f149:https TIME_WAIT
 TCP 192.168.29.57:62509 ec2-13-206-175-17:https ESTABLISHED
 TCP 192.168.29.57:62598 216.150.1.1:https ESTABLISHED
 TCP 192.168.29.57:63683 172.217.118.4:https TIME_WAIT
 TCP 192.168.29.57:64019 ec2-13-235-227-119:https ESTABLISHED
 TCP 192.168.29.57:64263 49.44.116.246:http TIME_WAIT
 TCP 192.168.29.57:64996 14.98.52.6:https ESTABLISHED
 TCP [::1]:15161 Dhivya:51593 ESTABLISHED
 TCP [::1]:15161 Dhivya:51594 ESTABLISHED
 TCP [::1]:15161 Dhivya:64902 ESTABLISHED
 TCP [::1]:51593 Dhivya:15161 ESTABLISHED
 TCP [::1]:51594 Dhivya:15161 ESTABLISHED
 TCP [::1]:64902 Dhivya:15161 ESTABLISHED
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:49414 [2603:1040:a06:6::2]:https ESTABLISHED
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:49830 [2001:4860:4828:400::]:https TIME_WAIT
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:49869 [2001:4860:482c:400::]:https ESTABLISHED
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:50632 [2603:1063:2001:1936::365:ff1]:https ESTABLISHED
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:50636 [2603:1063:2001:1916::365:ff1]:https ESTABLISHED
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:50677 sf-in-f119:https ESTABLISHED
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:51001 [2606:4700:3035::6815:3722]:https ESTABLISHED
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:51080 [2405:200:1630:a01::b854:dd28]:http TIME_WAIT
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:51082 [2600:1901:1:7c5::]:https ESTABLISHED
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:51230 nv-in-f157:https TIME_WAIT
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:51244 reliance:domain TIME_WAIT
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:51336 reliance:domain TIME_WAIT
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:51603 [2405:200:1630:a03::312c:c590]:https CLOSE_WAIT
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:51767 tzdelb-bf-in-x03:https TIME_WAIT
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:51870 reliance:domain TIME_WAIT
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:52186 tzdelb-bk-in-x03:https ESTABLISHED
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:52929 tzdelb-bk-in-x03:https TIME_WAIT
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:53085 lcmaaa-an-in-x03:https TIME_WAIT
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:53516 lcmaaa-an-in-x03:https TIME_WAIT
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:53669 reliance:domain TIME_WAIT
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:53833 reliance:domain TIME_WAIT
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:53834 [2606:4700:83b3:ce32:c5fe:308:2d49:6da5]:https TIME_WAIT
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:53835 [2606:4700:83b3:ce32:c5fe:308:2d49:6da5]:https TIME_WAIT
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:54068 cm-in-f138:https ESTABLISHED
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:55161 reliance:domain TIME_WAIT
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:55326 [2603:1040:a06:6::2]:https ESTABLISHED
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:55355 [2001:4860:4840:400::]:https TIME_WAIT
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:55744 reliance:domain TIME_WAIT
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:55785 lcmaaa-an-in-x03:https TIME_WAIT
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:55895 lcmaaa-an-in-x03:https TIME_WAIT
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:56009 edge-dgw6-shv-02-del3:https ESTABLISHED
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:56594 instagram-p36-shv-02-del3:https ESTABLISHED
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:56923 reliance:domain TIME_WAIT
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:57256 [2603:1046:c06:c76::2]:https ESTABLISHED
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:57434 [2606:4700:9c61:d8b7:9ac6:2d8:ccf5:ac50]:https ESTABLISHED
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:57866 reliance:domain TIME_WAIT
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:58002 lcmaaa-an-in-x02:https TIME_WAIT
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:58012 lcboma-bf-in-x03:https ESTABLISHED
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:58161 edge-dgw6-shv-02-del3:https ESTABLISHED
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:58172 [2600:9000:2179:5e00:16:7a73:27c0:93a1]:https ESTABLISHED
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:58277 lcdels-in-f148:https ESTABLIS
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:58309 reliance:domain TIME_WAIT
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:58517 [2606:4700:9c63:ce32:c5c6:2d8:2d49:6da5]:https TIME_WAIT
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:59944 reliance:domain TIME_WAIT
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:61143 [2606:4700:9c62:7cbc:c2fe:de8:5ff2:75c4]:https ESTABLISHED
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:61144 [2405:200:1630:188::ae0]:https ESTABLISHED
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:61669 [2405:200:1630:188::ae0]:https ESTABLISHED
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:61724 reliance:domain TIME_WAIT
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:62702 reliance:domain TIME_WAIT
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:62872 reliance:domain TIME_WAIT
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:62986 reliance:domain TIME_WAIT
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:63077 lcmaaa-an-in-x08:https TIME_WAIT
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:63290 [2606:4700:83b1:d8b7:9ac6:308:ccf5:ac50]:https ESTABLISHED
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:63420 lcmaaa-an-in-x03:https TIME_WAIT
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:63839 lcdels-in-f95:https ESTABLISHED
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:63923 nu-in-f95:https ESTABLISHED
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:64616 bom07s45-in-x0e:https ESTABLISHED
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:64715 lcmaaa-an-in-x03:https TIME_WAIT
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:64905 [2600:9000:2179:7600:16:7a73:27c0:93a1]:https ESTABLISHED
 TCP [2405:201:e006:b044:d036:7e53:4c84:d865]:65533 nv-in-f157:https TIME_WAIT

**5.arp -a**
C:\Users\acer&gt;arp -a
Interface: 192.168.29.57 --- 0xf
 Internet Address Physical Address Type
 192.168.29.1 ac-10-07-97-e6-6b dynamic
 192.168.29.114 f0-a6-54-8b-dd-e5 dynamic
 192.168.29.170 04-e4-b6-3d-36-cc dynamic
 192.168.29.255 ff-ff-ff-ff-ff-ff static
 224.0.0.22 01-00-5e-00-00-16 static
 224.0.0.251 01-00-5e-00-00-fb static
 224.0.0.252 01-00-5e-00-00-fc static
 239.255.255.250 01-00-5e-7f-ff-fa static
 255.255.255.255 ff-ff-ff-ff-ff-ff static

**6.hostname**
C:\Users\acer&gt;hostname
Dhivya

**7.getmac**
C:\Users\acer&gt;getmac
Physical Address Transport Name
=================== ==========================================================
FC-6D-77-6C-71-B7 Media disconnected
FC-6D-77-6C-71-B3 \Device\Tcpip_{A9BEB744-4216-41EB-826D-7421D2203A5A}
74-D4-DD-CF-7E-C5 Media disconnected
N/A Hardware not present

**8.pathping**
C:\Users\acer&gt;pathping google.com
Tracing route to google.com [2404:6800:4007:81f::200e]
over a maximum of 30 hops:
 0 Dhivya [2405:201:e006:b044:d036:7e53:4c84:d865]
 1 2405:201:e006:b044:ae10:7ff:fe97:e66b
 2 * * *
Computing statistics for 25 seconds...
 Source to Here This Node/Link
Hop RTT Lost/Sent = Pct Lost/Sent = Pct Address
 0 Dhivya [2405:201:e006:b044:d036:7e53:4c84:d865]
 0/ 100 = 0% |
 1 5ms 0/ 100 = 0% 0/ 100 = 0% 2405:201:e006:b044:ae10:7ff:fe97:e66b
Trace complete.

**9.route print**
C:\Users\acer&gt;route print
===========================================================================
Interface List
 9...fc 6d 77 6c 71 b4 ......Microsoft Wi-Fi Direct Virtual Adapter
 17...fe 6d 77 6c 71 b3 ......Microsoft Wi-Fi Direct Virtual Adapter #2
 15...fc 6d 77 6c 71 b3 ......Intel(R) Wi-Fi 6E AX211 160MHz
 11...fc 6d 77 6c 71 b7 ......Bluetooth Device (Personal Area Network)
 4...74 d4 dd cf 7e c5 ......Realtek PCIe GbE Family Controller
 1...........................Software Loopback Interface 1
===========================================================================
IPv4 Route Table
===========================================================================
Active Routes:
Network Destination Netmask Gateway Interface Metric
 0.0.0.0 0.0.0.0 192.168.29.1 192.168.29.57 35
 127.0.0.0 255.0.0.0 On-link 127.0.0.1 331
 127.0.0.1 255.255.255.255 On-link 127.0.0.1 331
 127.255.255.255 255.255.255.255 On-link 127.0.0.1 331
 192.168.29.0 255.255.255.0 On-link 192.168.29.57 291
 192.168.29.57 255.255.255.255 On-link 192.168.29.57 291
 192.168.29.255 255.255.255.255 On-link 192.168.29.57 291
 224.0.0.0 240.0.0.0 On-link 127.0.0.1 331
 224.0.0.0 240.0.0.0 On-link 192.168.29.57 291
 255.255.255.255 255.255.255.255 On-link 127.0.0.1 331
 255.255.255.255 255.255.255.255 On-link 192.168.29.57 291
===========================================================================
Persistent Routes:
 None
IPv6 Route Table
===========================================================================
Active Routes:
 If Metric Network Destination Gateway
 15 51 ::/0 fe80::ae10:7ff:fe97:e66b
 1 331 ::1/128 On-link
 15 51 2405:201:e006:b044::/64 On-link
 15 291 2405:201:e006:b044:d036:7e53:4c84:d865/128
 On-link
 15 291 2405:201:e006:b044:eaca:2d23:92b4:4ee9/128
 On-link
 15 291 fe80::/64 On-link
 15 291 fe80::6e94:b473:4900:4676/128
 On-link
 1 331 ff00::/8 On-link
 15 291 ff00::/8 On-link
===========================================================================
Persistent Routes:
 None
**10.netsh wlan show interaces**
C:\Users\acer&gt;netsh wlan show interfaces
There is 1 interface on the system:
 Name : Wi-Fi
 Description : Intel(R) Wi-Fi 6E AX211 160MHz
 GUID : a9beb744-4216-41eb-826d-7421d2203a5a
 Physical address : fc:6d:77:6c:71:b3
 Interface type : Primary
 State : connected
 SSID : DhivyaDarshnee
 AP BSSID : 82:10:07:97:e6:6f
 Band : 5 GHz
 Channel : 157
 Connected Akm-cipher : [ akm = 00-0f-ac:02, cipher = 00-0f-ac:04 ]
 Network type : Infrastructure
 Radio type : 802.11ac
 Authentication : WPA2-Personal
 Cipher : CCMP
 Connection mode : Auto Connect
 Receive rate (Mbps) : 866.7
 Transmit rate (Mbps) : 866.7
 Signal : 96%
 Rssi : -38
 Profile : DhivyaDarshnee
 QoS MSCS Configured : 0
 QoS Map Configured : 0
 QoS Map Allowed by Policy : 0

**10. systeminfo**
C:\Users\acer&gt;systeminfo
Host Name: DHIVYA
OS Name: Microsoft Windows 11 Home Single Language
OS Version: 10.0.26300 N/A Build 26300
OS Manufacturer: Microsoft Corporation
OS Configuration: Standalone Workstation
OS Build Type: Multiprocessor Free
Registered Owner: acer
Registered Organization: N/A
Product ID: 00342-42784-08523-AAOEM
Original Install Date: 01-09-2025, 15:21:05
System Boot Time: 06-12-2026, 13:15:20
System Manufacturer: Acer
System Model: TravelMate P215-75-G2-TCO
System Type: x64-based PC
Processor(s): 1 Processor(s) Installed.
 [01]: Intel64 Family 6 Model 170 Stepping 4 GenuineIntel ~1200 Mhz
BIOS Version: INSYDE Corp. V1.05tt01a, 01-09-2025
Windows Directory: C:\Windows
System Directory: C:\Windows\system32
Boot Device: \Device\HarddiskVolume1
System Locale: en-us;English (United States)
Input Locale: 00004009
Time Zone: (UTC+05:30) Chennai, Kolkata, Mumbai, New Delhi
Total Physical Memory: 15,869 MB
Available Physical Memory: 3,925 MB
Virtual Memory: Max Size: 18,941 MB
Virtual Memory: Available: 2,991 MB
Virtual Memory: In Use: 15,950 MB
Page File Location(s): C:\pagefile.sys
Domain: WORKGROUP
Logon Server: \\DHIVYA
Hotfix(s): 5 Hotfix(s) Installed.
 [01]: KB5127694
 [02]: KB5054156
 [03]: KB5121794
 [04]: KB5132061
 [05]: KB5132688
Network Card(s): 3 NIC(s) Installed.
 [01]: Intel(R) Wi-Fi 6E AX211 160MHz
 Connection Name: Wi-Fi
 DHCP Enabled: Yes
 DHCP Server: 192.168.29.1
 IP address(es)
 [01]: 192.168.29.57
 [02]: fe80::6e94:b473:4900:4676
 [03]: 2405:201:e006:b044:1924:f537:4a7a:9bc4
 [04]: 2405:201:e006:b044:eaca:2d23:92b4:4ee9
 [02]: Realtek PCIe GbE Family Controller
 Connection Name: Ethernet
 Status: Media disconnected
 [03]: VirtualBox Host-Only Ethernet Adapter
 Connection Name: Ethernet 2
 Status: Hardware not present
Virtualization-based security: Status: Running
 Required Security Properties:
 Base Virtualization Support
 Available Security Properties:
 Base Virtualization Support
 Secure Boot
 DMA Protection
 UEFI Code Readonly
 SMM Security Mitigations 1.0
 Mode Based Execution Control
 APIC Virtualization
 Services Configured:
 Hypervisor enforced Code Integrity
 Services Running:
 Hypervisor enforced Code Integrity
 App Control for Business policy: Enforced
 App Control for Business user mode policy: Enforced
 Security Features Enabled:
Hyper-V Requirements: A hypervisor has been detected. Features required for Hyper-V will not be displayed.
```

## Result
Thus Execution of Network commands Performed 
