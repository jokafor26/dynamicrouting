# dynamicrouting

Dynamic Routing Protocols

Here I configure a few routers to implement dynamic routing protocols. Dynamic routing protocols enamel routers to automatically discover network topologies, share routing tables and take the best path to a node using algorithms.  
 <img width="569" height="464" alt="image" src="https://github.com/user-attachments/assets/7ee5d0b6-9f58-4fad-8ec4-950893510311" />


I configured my 3 switches first using these settings. Some commands I needed to get familiar with for this lab:
Show ip route 
Show ip rip database 
Show ip protocols 
Debug ip rip----------------------to turn undebug all

SwitchA configurations 
Switch> 
Switch>en 
Switch#config t 
Enter configuration commands, one per line. End with CNTL/Z. 
Switch(config)#hostname SwitchA 
SwitchA(config)#int vlan 1 
SwitchA(config-if)#ip address 180.10.32.100 255.255.224.0 
SwitchA(config-if)#no shut 
SwitchA(config-if)# 
SwitchA(config-if)#exit 
SwitchA(config)#ip default-gateway 180.10.32.1 

SwitchB configurations
Switch> 
Switch>en 
Switch#config t 
Enter configuration commands, one per line. End with CNTL/Z. 
Switch(config)#hostname SwitchB
SwitchB(config)#int vlan 1 
SwitchB(config-if)#ip add 180.10.64.100 255.255.224.0 
SwitchB(config-if)#no shut 
SwitchB(config-if)# 
SwitchB(config-if)#exit 
SwitchB(config)#ip default-gateway 180.10.64.1 
SwitchB(config)# 

SwitchC configurations
Switch> 
Switch>en 
Switch#config t 
Enter configuration commands, one per line. End with CNTL/Z. 
Switch(config)#hostname SwitchC 
SwitchC(config)#int vlan 1 
SwitchC(config-if)#ip add 180.10.96.100 255.255.224.0 
SwitchC(config-if)#no shut 
SwitchC(config-if)# 
SwitchC(config-if)#exit 
SwitchC(config)#ip default-gateway 180.10.96.1 
SwitchC(config)#exit 
SwitchC# 
SwitchC#copy run start

With the switches all done I went on to configure my routers. 
RouterA configurations then viewing my results 
Continue with configuration dialog? [yes/no]: no 
Press RETURN to get started! 
Router>en 
Router#config t 
Enter configuration commands, one per line. End with CNTL/Z. 
Router(config)#hostname RouterA 
RouterA(config)#int f 0/0 
RouterA(config-if)#ip add 180.10.32.1 255.255.224.0 
RouterA(config-if)#no shut 
RouterA(config-if)#int s0/0/0 
RouterA(config-if)#ip add 192.168.1.1 255.255.255.0 
RouterA(config-if)#clock rate 64000 
RouterA(config-if)#no shut 
%LINK-5-CHANGED: Interface Serial0/0/0, changed state to down 
RouterA(config)#int s0/1/0 
RouterA(config-if)#clock rate 64000 
RouterA(config-if)#ip add 192.168.2.1 255.255.255.0 
RouterA(config-if)#no shut
 <img width="728" height="246" alt="image" src="https://github.com/user-attachments/assets/4397493e-5981-4b83-8d73-919fdf476554" />


RouterB configurations then viewing my results 
Router>en 
Router#config t 
Enter configuration commands, one per line. End with CNTL/Z. 
Router(config)#hostname RouterB 
RouterB(config)#int f0/0 
RouterB(config-if)#ip add 180.10.64.1 255.255.224.0 
RouterB(config-if)#no shut 
RouterB(config-if)#int s0/0/0 4 
RouterB(config-if)#ip add 192.168.1.2 255.255.255.0 
RouterB(config-if)#no shut 
RouterB(config-if)#int s0/1/0 
RouterB(config-if)#ip add 192.168.3.1 255.255.255.0 
RouterB(config-if)#clock rate 64000 
RouterB(config-if)#no shut
 <img width="739" height="285" alt="image" src="https://github.com/user-attachments/assets/0e3abdb4-db6c-4025-919f-5f785e61c77b" />


RouterC configurations then viewing my results 
Continue with configuration dialog? [yes/no]: no 
Press RETURN to get started! 
Router>en 
Router#config t 
Enter configuration commands, one per line. End with CNTL/Z. 
Router(config)#hostname RouterC 
RouterC(config)#int f0/0 
RouterC(config-if)#ip add 180.10.96.1 255.255.224.0 
RouterC(config-if)#int s0/0/0 
RouterC(config-if)#ip add 192.168.2.2 255.255.255.0 
RouterC(config-if)#no shut 
RouterC(config-if)#int s0/ 
RouterC(config-if)#int s0/1/0 
RouterC(config-if)#ip add 192.168.3.2 255.255.255.0 
RouterC(config-if)#no shut 
RouterC(config-if)#^Z 
RouterC#
 <img width="711" height="266" alt="image" src="https://github.com/user-attachments/assets/44ae41e1-c6bf-4c0e-99d6-7cdbeff89339" />


Then I would configure RIP on the routers. Routing Information Protocol is a distance-vector routing protocol used in Internet Protocol networks for routing within an Autonomous System.
RouterA
RouterA#config t 
Enter configuration commands, one per line. End with CNTL/Z. 
RouterA(config)#router rip 
RouterA(config-router)#ver 2 
RouterA(config-router)#network 180.10.0.0 
RouterA(config-router)#network 192.168.1.0 
RouterA(config-router)#network 192.168.2.0 
RouterA(config-router)#no auto-summary
 <img width="696" height="580" alt="image" src="https://github.com/user-attachments/assets/21c393b5-acc2-46ee-b23d-f52535aa1332" />


RouterB
RouterB(config)#router rip 
RouterB(config-router)#ver 2 
RouterB(config-router)#network 180.10.0.0 
RouterB(config-router)#network 192.168.1.0 
RouterB(config-router)#network 192.168.3.0 
RouterB(config-router)#no auto-summary
 <img width="733" height="580" alt="image" src="https://github.com/user-attachments/assets/772ed742-892c-4fa4-9566-d72ed19eb420" />


RouterC 
RouterC(config)#router rip 
RouterC(config-router)#ver 2
RouterC(config-router)#network 180.10.0.0 
RouterC(config-router)#network 192.168.2.0 
RouterC(config-router)#network 192.168.3.0 
RouterC(config-router)#no auto-summary 
RouterC(config-router)#
 <img width="718" height="571" alt="image" src="https://github.com/user-attachments/assets/7782c711-4630-4c87-ac5f-fa343bf09b69" />


Here I configured Enhanced Interior Gateway Routing Protocol which is a cisco owned protocol that automatically shares routing information between routers within an Autonomous System. I would use Show ip route & Show ip protocols commands after to view changes.
EIGRP on RouterA
RouterA#config t 
Enter configuration commands, one per line. End with CNTL/Z. 
RouterA(config)#no router rip 
RouterA(config-router)#router eigrp 100 
RouterA(config-router)#network 180.10.0.0 
RouterA(config-router)#network 192.168.1.0 
RouterA(config-router)#network 192.168.2.0 
RouterA(config-router)#no auto-summary
 <img width="594" height="464" alt="image" src="https://github.com/user-attachments/assets/174ca7fd-67f5-4e7b-96ea-b96616489ec6" />


EIGRP on RouterB
RouterB(config)#no router rip 
RouterB(config-router)#router eigrp 100 
RouterB(config-router)#network 180.10.0.0 
RouterB(config-router)#network 192.168.1.0 
RouterB(config-router)#network 192.168.3.0 
RouterB(config-router)#no auto-summary
 <img width="610" height="489" alt="image" src="https://github.com/user-attachments/assets/4b84c201-8fb1-4988-9582-58596f9cfd4a" />


EIGRP on RouterC
RouterC(config)#no router rip
RouterC(config-router)#router eigrp 100 
RouterC(config-router)#network 180.10.0.0 
RouterC(config-router)#network 192.168.2.0 
RouterC(config-router)#network 192.168.3.0 
RouterC(config-router)#no auto-summary 
RouterC(config-router)# 
 <img width="899" height="729" alt="image" src="https://github.com/user-attachments/assets/69566b28-2838-4cad-913e-6618e31ef668" />


The last protocol I configured was Open Shortest Path First. This is widely used and open standard interior gateway link state routing protocol that finds the best path for data packets.  
OSPF on RouterA
RouterA#config t 
RouterA(config)#no router eigrp 100 
RouterA(config)#no router ospf 1 
RouterA(config-router)#network 180.10.0.0 0.0.0.255.255 area 0 
RouterA(config-router)#network 192.168.1.0 0.0.0.0.255 area 0 
RouterA(config-router)#network 192.168.2.0 0.0.0.255 area 0 
RouterC(config-router)#network 180.10.0.0 0.0.255.255 area 0 
RouterC(config-router)#network 192.168.2.0 0.0.0.255 area 0 
RouterC(config-router)#network 192.168.3.0 0.0.0.255 area 0 

OSPF on RouterB 
RouterB>en 
RouterB#config t 
RouterB(config)#no router eigrp 100 
RouterB(config-router)#router ospr 1 
RouterB(config-router)#network 180.10.0.0 0.0.255.255 area 0 
RouterB(config-router)#network 192.168.1.0 0.0.0.255 area 0 
RouterB(config-router)#network 192.168.3.0 0.0.0.255 area 0 
RouterB(config-router)#no auto-summary 

OSPF on RouterC 
RouterC>en 
RouterC#config t 
RouterC(config)#no router eigrp 100 
RouterC(config-router)#router ospf 1 10 
RouterC(config-router)#network 180.10.0.0 0.0.255.255 area 0
RouterC(config-router)#network 192.168.2.0 0.0.0.255 area 0
RouterC(config-router)#network 192.168.3.0 0.0.0.255 area 0

Checked the Host ip configuration
 <img width="599" height="527" alt="image" src="https://github.com/user-attachments/assets/adfda98a-f3ff-4866-899f-7bc6fa3a83a2" />

Tested connectivity between 2 nodes.

 <img width="896" height="486" alt="image" src="https://github.com/user-attachments/assets/6252a9b9-b876-4c1b-b087-95711b55c0ff" />


 
