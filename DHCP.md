# 1. Host (Ubuntu) configuration

Configure NetworkManager:

    IP: 192.168.1.1
    Bcast: 192.168.1.255
    Mask: 255.255.255.0
    Gateway: 192.168.1.0
    DNS: 10.17.0.4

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

Configure NAT to be set up permanently:

Edit:

    sudo vi /etc/rc.local

and paste:

    #!/bin/sh -e

    /sbin/iptables -P FORWARD ACCEPT
    /sbin/iptables --table nat -A POSTROUTING -o eno1 -j MASQUERADE

Make file executable

    sudo chmod +x /etc/rc.local

Configure IP forwarding:

Edit:

    sudo vi /etc/sysctl.conf

and uncomment/paste:

    net.ipv4.ip_forward = 1

Enable forwarding changes:

    sudo sysctl -p /etc/sysctl.conf

# 2. Dom0 configuration
To setup bridge and get IP on the target (Dom0):

Create a script if you like:

    vi bridge.sh 

And put into the following code:

    #!/bin/sh

    brctl addbr xenbr0
    brctl stp xenbr0 off
    brctl setfd xenbr0 0
    brctl addif xenbr0 eth0
    ifconfig eth0 up
    ifconfig xenbr0 up
    dhclient xenbr0

Or if using NFS root:

    set -x
    mount -o remount,exec /run
    R=/run/root
    IPADDR=`ifconfig  | grep 'inet addr:'| grep -v '127.0.0.1' | cut -d: -f2 | awk '{ print $1}'`

    mkdir -p "$R/proc" "$R/usr" "$R/dev"
    cp -r /bin /lib /sbin bridge.sh "$R"
    cp -r /usr/sbin "$R/usr/sbin"
    cat > "$R/script" <<EOF
    mount -t proc none /proc
    PATH=$PATH:"/sbin"

    rm /bin/hostname /bin/ifconfig
    ln -s /bin/busybox /bin/ifconfig

    brctl addbr xenbr0
    brctl stp xenbr0 off
    brctl setfd xenbr0 0
    brctl addif xenbr0 eth0
    ifconfig eth0 0.0.0.0
    ifconfig xenbr0 "$IPADDR"

    umount /proc
    EOF
    chroot "$R" busybox sh script
    rm -r "$R"
