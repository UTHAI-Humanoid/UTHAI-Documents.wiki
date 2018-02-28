### 1. Overview
How to configure the network for MPC(Motion PC) and PPC(Perception PC) of the robot, as well as the Wi-Fi switch and the OPC(Operating PC).  
  
### 2. Network setting
![네트워크 구성](https://github.com/ROBOTIS-GIT/ROBOTIS-Documents/raw/master/wiki-images/ROBOTIS-THORMANG3/THORMANG3_network_map.png)  

#### 2.1 AP Setting
- AP Common Information  
  - Model : D-Link DIR-806A  
  - Account  
    - User : admin  
    - PW : admin  
    
  > Reference : [Manual](ftp://ftp.dlink.ru/pub/Router/DIR-806A/Data_sh/)
  
1. AP Server  
  - Router Mode(Orange light)  
  - IP Address : 10.17.3.1  
  - WiFi Name (2.4G) : THORMANG-Sxx      (xx : number)
  - WiFi Name (5G)   : THORMANG-Sxx-5G   (xx : number)
  - WiFi Password    : 11111111
  
2. AP in THORMANG3  
 - Repeater Mode(Green light)  
  
#### 2.2 PC Setting  
1. MPC (Motion PC)  
  * IP Address : 10.17.3.30  
  * Netmask : 255.255.255.0  
  * Gateway : 10.17.3.1  
  
2. PPC (Perception PC)  
  * IP Address : 10.17.3.35  
  * Netmask : 255.255.255.0  
  * Gateway : 10.17.3.1  
  
3. OPC (Operating PC)  
  * IP Address : 10.17.3.100  
  * Netmask : 255.255.255.0  
  * Gateway : 10.17.3.1  
  

<br>[[&lt;&lt; Back|THORMANG3 User's Guide]]