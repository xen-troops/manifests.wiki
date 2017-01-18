Install DHCP server:

    sudo apt-get install isc-dhcp-server

Edit its configuration:

    sudo vi /etc/dhcp/dhcpd.conf

And set it to something like:

    default-lease-time 600;
    max-lease-time 7200;

    # If this DHCP server is the official DHCP server for the local
    # network, the authoritative directive should be uncommented.
    authoritative;

    option domain-name-servers 10.17.0.4, 10.17.0.3;

    subnet 192.168.1.0 netmask 255.255.255.0 {
            option routers 192.168.1.1;
            option subnet-mask 255.255.255.0;
            option broadcast-address 192.168.1.255;
            option netbios-name-servers 192.168.1.1;

            range 192.168.1.100 192.168.1.200;
    }

    host m3 {
            hardware ethernet 2E:09:0A:00:A0:41;
            fixed-address 192.168.1.21;
    }

Configure NAT:

    sudo vi /etc/rc.local

    /sbin/iptables -P FORWARD ACCEPT
    /sbin/iptables --table nat -A POSTROUTING -o eno1 -j MASQUERADE

To setup bridge and get IP on the target (Dom0):

    vi bridge.sh 

    #!/bin/sh

    brctl addbr xenbr0
    brctl stp xenbr0 off
    brctl setfd xenbr0 0
    brctl addif xenbr0 eth0
    ifconfig eth0 up
    ifconfig xenbr0 up
    dhclient xenbr0

Configure NetworkManager:

    IP: 192.168.1.1
    Bcast: 192.168.1.255
    Mask: 255.255.255.0
    DNS: 10.17.0.4

Configure IP forwarding:

    sudo vi /etc/sysctl.conf and add the following line:

    net.ipv4.ip_forward = 1

Enable forwarding changes:

    sudo sysctl -p /etc/sysctl.conf
