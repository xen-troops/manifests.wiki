By default U-Boot is w/o networking: to enable "setenv ethact=ravb"
Unset bootargs
http://ports.ubuntu.com/ubuntu-ports/dists/xenial-updates/main/installer-arm64/current/images/netboot/ubuntu-installer/arm64/
https://help.ubuntu.com/community/Xen

Dom0 bridge:
`#!/bin/sh`

`brctl addbr xenbr0`
`brctl stp xenbr0 off`
`brctl setfd xenbr0 0`
`brctl addif xenbr0 eth0`
`dhclient xenbr0`