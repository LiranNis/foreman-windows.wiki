# Common issues
## 1. Error 404 trying to download template in WinPE
This issue can occur in few situations:
1. The template server name is incorrect for example if you use your foreman-proxy as the template server, ensure you accessing the proxy server.
2. You are accessing the server from the wrong IP, while accessing a template URL foreman will send you the template that assigned to your IP, if your IP is not the one that registered in foreman (the provisioning interface IP), foreman will return 404.  

## 2. Error 404 - accessing with the wrong NIC
This issue occurred to me when I had few NICs on the foreman proxy DHCP LAN,  
then I discovered that when your subnet IPAM set as DHCP with range (from and to parameters), while running foreman-installer it will add to your dhcpd.conf a pool with that range, this setting provides the "suggest new ip" feature the second NIC will get IP from this pool and might be the NIC that will access the templates during the WinPE stage (access with wrong IP to the template for more information see issue 1), changing IPAM to none and rerunning the foreman-installer on the proxy without from and to will solve this.

