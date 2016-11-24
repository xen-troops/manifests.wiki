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

Setup build environment:

    source poky/oe-init-build-env
    cp $WORK/meta-demo/meta-rcar-gen3-xen/doc/*.conf ./conf/

Build the stuff:

    bitbake core-image-minimal

Put binaries on your sdcard with one linux partition with ext3 fs:

    export BINARIES=$WORK/build/tmp/deploy/images/salvator-x-xen-dom0
    export SDCARD=/media/<user>/<UUID>
    sudo tar -xf $BINARIES/core-image-minimal-salvator-x-xen-dom0.tar.bz2 -C $SDCARD
    sudo cp $BINARIES/xen-salvator-x-xen-dom0.uImage $SDCARD/boot/xen-uImage
    sudo cp $BINARIES/Image-r8a7795-salvator-x-dom0.dtb $SDCARD/boot/r8a7795-salvator-x-dom0.dtb



