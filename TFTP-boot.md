To use TFTP boot for R-Car Gen3 based boards you have to setup both Host and Device sides. 

1. Setting up TFTP on Host.
1.1 Setting the static IP.
It is up to you what way you prefer to use for setting static IP on your Host. One of the possible ways is to modify /etc/network/interfaces file.

1.1.1 Open your /etc/network/interfaces file for editing and add next lines to it:
auto <interface>
iface <interface> inet static
	address 192.168.1.20
	netmask 255.255.255.0
	gateway 192.168.1.254
        dns-nameservers 8.8.8.8 8.8.4.4

1.1.2 Restart your networking services to put your new settings into effect
sudo service networking restart.
sudo service network-manager restart
sudo service networking restart
sudo service resolvconf restart

1.1.3 Use ifconfig to confirm your new static IP

