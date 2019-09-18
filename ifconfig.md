This is the Linux-equivalent of 'ipconfig'. This will show you your IP address, netmask, HWaddr (MAC address), among many other things. A common variant of ipconfig will show you something like: (Below is the eth0 interface example)  

               Link encap:Ethernet  HWaddr 00:0F:20:CF:8B:42
           inet addr:192.168.1.128  Bcast:  Mask:255.255.255.192
           UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
           RX packets:2472694671 errors:1 dropped:0 overruns:0 frame:0
           TX packets:44641779 errors:0 dropped:0 overruns:0 carrier:0
           collisions:0 txqueuelen:1000
           RX bytes:1761467179 (1679.7 Mb)  TX bytes:2870928587 (2737.9 Mb)
           Interrupt:28

(Example taken from [here](https://en.wikipedia.org/wiki/Ifconfig).)