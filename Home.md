Welcome to the manifests wiki!

Currently the first drop of the functional build is wrapped by the repo with the manifest from this project.
You could download and build the stuff with steps as below(adjusted version of http://elinux.org/R-Car/Boards/Yocto-Gen3).

Setup your Ubuntu:

    sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib build-essential chrpath socat libsdl1.2-dev xterm python-crypto

Download yocto layers:

    cd <your-folder>
    repo init -u git@github.com:xen-troops/manifests.git -b 2017
    repo sync
    
Strange step for the meta-renesas layer:

    export WORK=`pwd`
    cd $WORK/meta-renesas
    export PATCH_DIR=meta-rcar-gen3/docs/sample/patch/patch-for-linaro-gcc
    patch -p1 < ${PATCH_DIR}/0001-rcar-gen3-add-readme-for-building-with-Linaro-Gcc.patch
    unset PATCH_DIR
    cd -

Download evaluation version of proprietary graphics and multimedia drivers from Renesas.

- To download Multimedia and Graphics library, please use the following [link](https://www.renesas.com/en-us/software/D6000290.html).

- To download related Linux drivers, please use the following [link](https://www.renesas.com/en-us/media/secret/solutions/automotive/rcar-demoboard/R-Car_Gen3_Series_Evaluation_Software_Package_of_Linux_Drivers-20160906.zip)

\

    mkdir $WORK/proprietary
    #unzip archives above to $WORK/proprietary

Populate meta-renesas with proprietary software packages. (OPTIONAL)

    export PKGS_DIR=$WORK/proprietary
    cd $WORK/meta-renesas
    sh meta-rcar-gen3/docs/sample/copyscript/copy_evaproprietary_softwares.sh -f $PKGS_DIR
    unset PKGS_DIR

Setup build environment:

    source poky/oe-init-build-env
    cp $WORK/meta-demo/meta-rcar-gen3-xen/doc/*.conf ./conf/

Build the stuff:

    bitbake core-image-minimal
    OR
    bitbake core-image-weston

Put binaries on your sdcard with one linux partition with ext3 fs:

    export BINARIES=$WORK/build/tmp/deploy/images/salvator-x-xen-dom0
    export SDCARD=/media/<user>/<UUID>
    export ROOTFS_PKG=core-image-weston-salvator-x-xen-dom0.tar.bz2
    OR
    export ROOTFS_PKG=core-image-minimal-salvator-x-xen-dom0.tar.bz2

    sudo tar -xf $BINARIES/$ROOTFS_PKG -C $SDCARD
    sudo cp $BINARIES/xen-salvator-x-xen-dom0.uImage $SDCARD/boot/xen-uImage
    sudo cp $BINARIES/Image-r8a7795-salvator-x-dom0.dtb $SDCARD/boot/r8a7795-salvator-x-dom0.dtb

    sudo 

