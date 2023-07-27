
# BASIC NETWORKING COMMANDS

## IPCONFIG
IPCONFIG command is used to display the IPv4, IPv6, subnet mask, default Gateway of all the network adapters in the system.
![image](https://github.com/giridharan-6701/basic_network_commands/assets/94190302/71d8fe24-e044-4198-8942-fbd40cda85c3)

### IPCONFIG Command be used with the following Parameters: -
-> IPCONFIG /all -- This command also works similar like IPCONFIG, additionally it provides extra details like DNS Server Address, DHCP Server Address, IP's Lease Period.
![image](https://github.com/giridharan-6701/basic_network_commands/assets/94190302/f4758ab0-0acb-44ff-a1e9-648f2762be90)

-> IPCONFIG /renew -- This command is used to renew the IP Information that is released using the above II command.
![image](https://github.com/giridharan-6701/basic_network_commands/assets/94190302/d5d1eaf5-b85f-4a45-810b-1465b3b16e3b)

-> IPCONFIG /release -- This command is used to release the current IP Information for a specified network Adapter. This command is used before renewing IP Address from DHCP Server
![image](https://github.com/giridharan-6701/basic_network_commands/assets/94190302/692e84d3-d25a-4ffb-81ff-2b0839642afc)

-> IPCONFIG /displaydns -- This command is used to display the DNS Information of the website that is stored in the DNS Resolver Cache.
![image](https://github.com/giridharan-6701/basic_network_commands/assets/94190302/79127e11-5aee-4d86-841d-8332ad36311b)

-> IPCONFIG /flushdns -- This command is used to clear or flush the DNS Information of the Website that is Stored in the DNS Resolver Cache.
![image](https://github.com/giridharan-6701/basic_network_commands/assets/94190302/7693e2d8-e84e-41e1-a7fc-655fddea4687)

-> IPCONFIG /registerdns -- This command manually registers DNS Record for the specific Network Adapter.
![image](https://github.com/giridharan-6701/basic_network_commands/assets/94190302/417c5b09-6a0b-4bc2-b2ce-5065694dcc3f)

## PING 
PING Command is used to test the reachability of the Host in the IP Network by sending the ICMP Packets.
![image](https://github.com/giridharan-6701/basic_network_commands/assets/94190302/6277c110-666e-4213-97c4-53aac56ffc70)

### PING Command can be used with the following parameters: -
-> ping -n 5 [www.twitter.com](http://www.twitter.com/) This command is used to test the reachability of the twitter website and adding a flag of -n 5 specifies the count of ICMP Packet need to be sent.
![image](https://github.com/giridharan-6701/basic_network_commands/assets/94190302/416123cf-c661-424f-a248-2acb4637c48f)

-> ping -w 3000 [www.twitter.com](http://www.twitter.com/) This command also serves the same purpose of PING I Command, additionally we are adding a flag -w 3000 which specifies the timeout of the packet to drop if it does'nt received reply from the host after the specified time. The Default Value is 1000 millisecond (ie) 1 second.
![image](https://github.com/giridharan-6701/basic_network_commands/assets/94190302/946f95f1-a044-4f5b-98e5-c5eaa1263bf3)

-> ping -l 64 [www.twitter.com](http://www.twitter.com/) This command also serves same purpose as PING I Command, additionally we are adding a flag -l 64 which specifies the size of the ICMP Packets in Bytes. The Default Packet size is 32 Bytes.
![image](https://github.com/giridharan-6701/basic_network_commands/assets/94190302/6c3b6919-293b-40aa-9d21-38d7361215dd)

-> ping -f [www.twitter.com](http://www.twitter.com/) This Command also serves the same purpose as PING I Command, additionally we are adding a flag -f which means DO NOT FRAGMENT, Usually in ping command fragmentation is enabled which means breaking the packets into smaller fragments to prevent data loss in transmit. The Purpose of providing DO NOT FRAGMENT is to check the Maximum Packet size required for transmission.
![image](https://github.com/giridharan-6701/basic_network_commands/assets/94190302/043ec3d3-0a2b-42aa-8255-7649923851ca)

## TRACERT
Tracert Command is used to display the routing path that the packet transmitted from source to destination, How much devices it traversed during transmission, Number of Hops it has taken all the details can be shown.
![image](https://github.com/giridharan-6701/basic_network_commands/assets/94190302/320ca4ea-cce6-4d14-a1f1-5fa73fb3bacc)

## NSLOOKUP
NSLOOKUP Simply means retriving Domain name information regarding the specified dns address from the DNS Server. We can also perform reverse dns search by inputting the IP address of the domain and display the details about its Domain Name.
![image](https://github.com/giridharan-6701/basic_network_commands/assets/94190302/47b1f11a-6f6d-4bb4-a278-dbd8af15c8cb)

### NSLOOKUP Command can be used with the Following Parameters: -
-> nslookup -type=soa www.twitter.com This Command retrieve information regarding the Specified Domain Name, additionally we are providing the flag -type=soa which provides authoritative response like displaying primary server name and other details of the specified domain.
![image](https://github.com/giridharan-6701/basic_network_commands/assets/94190302/f72d5c2a-20bd-4b03-a1fd-8000967c8582)

## NETSTAT
NETSTAT Command abbrevation is Network Statistics, that is used to display all active TCP Connection, Ports on which computer is listening, Ethernet Statistics, IPv4 Statistics, IPv6 Statistics. Without providing any flags netstat command will print all the TCP Connection.
![image](https://github.com/giridharan-6701/basic_network_commands/assets/94190302/094c3323-c635-4e25-854c-2a299f032c68)

### NETSTAT Command can be used with the following Parameters: -
-> netstat -a This command will print all the TCP Connections, all the ports in TCP, UDP is listening.
![image](https://github.com/giridharan-6701/basic_network_commands/assets/94190302/519487ba-06f5-45ca-ad3f-22c5804cc4b4)

-> netstat -e This command will print the network statistics details that includes number of bytes and packets sent and received.
![image](https://github.com/giridharan-6701/basic_network_commands/assets/94190302/7913a661-bf01-4a6d-80ae-5d1027a38923)

-> netstat -o This Command will print TCP Connection with the Process ID(PID).In Task Manager->Processes we can find the Application based on the PID.
![image](https://github.com/giridharan-6701/basic_network_commands/assets/94190302/4271a5c8-0072-413a-be5d-c192389661bc)

-> netstat -r This command will print the routing table.
![image](https://github.com/giridharan-6701/basic_network_commands/assets/94190302/88bd04df-09b6-4b50-bf4f-116ef88e464d)

-> netstat -s This Command Provides the Statistical details about TCP, UDP, IPv4, IPv6 that contains number of packets received in each protocol,etc.
![image](https://github.com/giridharan-6701/basic_network_commands/assets/94190302/72b07f5d-6ad9-4028-bcbb-feb2b3a6ee13)

-> netstat -p protocol This command is used get statistical details about specific protocols.
![image](https://github.com/giridharan-6701/basic_network_commands/assets/94190302/fd46cf1d-a24a-46c7-afa3-10db91dd31b9)

-> netstat /? - This command will print the manual page of the netstat command.
![image](https://github.com/giridharan-6701/basic_network_commands/assets/94190302/1f70428a-ddb6-4c17-86ed-5e847e8166bd)

## ARP
ARP Stands for Address Resolution Protocol, that is used to map the IP Address with its respective MAC Address.
![image](https://github.com/giridharan-6701/basic_network_commands/assets/94190302/761d60b9-042f-4131-97bf-05f96a817358)
