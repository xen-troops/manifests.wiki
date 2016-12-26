To use TFTP boot feature for R-Car Gen3 based boards you have to setup both Host and Device sides. 

1. Set up TFTP on Host side.

1.1 Set up the static IP.
It is up to you what way you prefer to use for setting static IP on your Host machine.
One of the possible ways is to modify /etc/network/interfaces file.

1.1.1 Open your /etc/network/interfaces file for editing and put next lines to it.

    auto <interface>
    iface <interface> inet static
    address 192.168.1.20
    netmask 255.255.255.0
    gateway 192.168.1.254
    dns-nameservers 8.8.8.8 8.8.4.4

1.1.2 Restart your networking services to put your new settings into effect.

    sudo service network-manager restart
    sudo service networking restart
    sudo service resolvconf restart

The next action might be needed for setting up interface.

    sudo ifup <interface>

1.1.3 Use ifconfig to confirm your new settings.

1.2. Setting up TFTP Server.

1.2.1 Install following packages.

sudo apt-get install xinetd tftpd tftp

1.2.2 Create /etc/xinetd.d/tftp file and put this entry to it.

    service tftp
    {
    protocol        = udp
    port            = 69
    socket_type     = dgram
    wait            = yes
    user            = nobody
    server          = /usr/sbin/in.tftpd
    server_args     = /tftpboot
    disable         = no
    }

1.2.3 Create a folder /tftpboot. The folder name should match whatever you gave in server_args.

    sudo mkdir /tftpboot
    sudo chmod -R 777 /tftpboot
    sudo chown -R nobody /tftpboot

1.2.4 Restart the xinetd service.

    sudo service xinetd restart

1.3. Create symbolic links

1.3.1. For usability create symbolic links to images that are needed to boot board.

    sudo ln -s /PATH_TO_YOCTO/build/tmp/deploy/images/salvator-x-xen-dom0/Image-salvator-x-xen-dom0.bin /tftpboot/Image
    sudo ln -s /PATH_TO_YOCTO/build/tmp/deploy/images/salvator-x-xen-dom0/xenpolicy-salvator-x-xen-dom0 /tftpboot/xenpolicy-4.8.0-rc
    sudo ln -s /PATH_TO_YOCTO/build/tmp/deploy/images/salvator-x-xen-dom0/Image-r8a7795-salvator-x-dom0.dtb /tftpboot/r8a7795-salvator-x-dom0.dtb
    sudo ln -s /PATH_TO_YOCTO/build/tmp/deploy/images/salvator-x-xen-dom0/xen-salvator-x-xen-dom0.uImage  /tftpboot/xen-uImage

2. Set up TFTP on Device side.
On Device side the actions are pretty simple.

2.1 Just set proper environment by adding next lines commands from the U-Boot command line. The serverip should match whatever you set on Host side.

    setenv ipaddr 192.168.1.21
    setenv serverip 192.168.1.20
    setenv bootcmd run bootcmd_xen_tftp
    setenv xen_load_tftp tftp 0x48080000 xen-uImage
    setenv xenpolicy_load_tftp tftp 0x7c000000 xenpolicy-4.8.0-rc
    setenv kernel_load_tftp tftp 0x7a000000 Image
    setenv dtb_load_tftp tftp 0x48000000 r8a7795-salvator-x-dom0.dtb
    setenv bootcmd_xen_tftp 'run xen_load_tftp; run dtb_load_tftp; run kernel_load_tftp; run xenpolicy_load_tftp; bootm 0x48080000 - 0x48000000'
    saveenv

2.2 Use printenv to confirm your new settings.


