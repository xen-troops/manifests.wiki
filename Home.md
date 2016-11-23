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
