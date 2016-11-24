Welcome to the manifests wiki!

Currently the first drop of the functional build is wrapped by the repo with the manifest from this project.
You could download and build the stuff with following steps:

    cd <your-folder>
    repo init -u git@github.com:xen-troops/manifests.git -b 2017
    repo sync
    
    export WORK=`pwd`
    
    cd $WORK/meta-renesas
    export PATCH_DIR=meta-rcar-gen3/docs/sample/patch/patch-for-linaro-gcc
    patch -p1 < ${PATCH_DIR}/0001-rcar-gen3-add-readme-for-building-with-Linaro-Gcc.patch
    unset PATCH_DIR
    cd -

    source poky/oe-init-build-env
    
    cp $WORK/meta-demo/meta-rcar-gen3-xen/doc/*.conf ./conf/
    
    bitbake core-image-minimal

Steps to get the board running with built binaries will be provided soon.

sudo tar -xf $WORK/tmp/deploy/images/salvator-x-xen-dom0/core-image-minimal-salvator-x-xen-dom0.tar.bz2 -C /media/<sdcard_path>
sudo cp $WORK/tmp/deploy/images/salvator-x-xen-dom0/xen-salvator-x-xen-dom0.uImage /media/<sdcard_path>/boot/xen-uImage
sudo cp $WORK/tmp/deploy/images/salvator-x-xen-dom0/Image-r8a7795-salvator-x-dom0.dtb /media/aanisov/<sdcard_path>/boot/r8a7795-salvator-x-dom0.dtb

