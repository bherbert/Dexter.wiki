# Dexter Networking

Dexter has an RJ-45 connector for CAT5 Ethernet connection. Because of issues with the Linux stack, WiFi adapters are not supported at this time (as of April 2018).

 Although Dexter does have the ability to connect directly to the internet via a CAT5 cable to a local router, the easiest way to connect from a PC is to simply connect that CAT5 cable directly between the network port on the PC and Dexter. This is perfectly acceptable and works very well. 
 
The network adapter on the PC should be configured to the 192.168.1. network. In the past, Dexter has defaulted to 192.168.1.142 so any other address is fine for the PC adapter. The PC's WiFi adapter can remain connected to local WiFi at the same time. 

In the future Dexter will use DHCP, so it's IP address will be whatever is assigned by the router when it is network connected. Your computer configuration needn't change. You can log into your router and look at the connected devices to find it, or on

- Android Smartphone: 
	- Install and use the Fing app
- Linux / Mac: 
	- use `arp -a`. You may need to ping broadcast first. 
	- or `sudo apt-get nmap` and then `nmap -rP IP/24` where IP is your local network address. e.g. 192.168.1.1
- Windows: 
	- `arp -a` returns the ip address, but no machine names. 
	- you can also download and install
[Advanced IP Scanner](http://www.advanced-ip-scanner.com).

Once you are connected, you can shell into Dexter to update the [firmware](Firmware.md), or do development in the onboard Linux OS, or just connect via [DDE](DDE.md) to develop and run jobs. 

You generally should NOT need to actually give Dexter access to the internet, but if you need that for some reason, you will need that CAT5 cable to run between Dexter and your Router. After a restart, Dexter should automatically connect and have internet access. You can test that with `ping www.google.com` (press Ctrl+C to stop). If it works, great! If not, here are some common errors and how to resolve them.

- *"Network is unreachable"* - There is no internet connection. 

	Check that Dexter is on the same network as your router. E.g. If your local network is 192.168.0. you will need to edit the IP address in both Dexter and DDE. In Dexter, 

	`sudo nano /etc/network/interfaces`
	
	and edit the IP there. In DDE, you will need to change the default address for your Dexter robot in the *dde_init.j*s file in your documents *dde_apps* folder. E.g.

	`persistent_set("default_dexter_ip_address", "192.168.0.142")` 

- *"Unknown host"* - The DNS system could not resolve the name to an IP address. 

	Try `ping 8.8.8.8` instead. If you CAN ping 8.8.8.8 but still have no DNS (e.g. ping www.google.com) fails, then try adding 
`nameserver 8.8.8.8`
to a file called  /etc/resolvconf/resolv.conf.d/base
E.g.

	1. `sudo nano  /etc/resolvconf/resolv.conf.d/base `
	2. append the line:  `nameserver 8.8.8.8 `
	3. Save the edit, then restart.   

See also:

- [General information on Network configuration for servers](https://help.ubuntu.com/lts/serverguide/network-configuration.html). Dexter is basically a server. 