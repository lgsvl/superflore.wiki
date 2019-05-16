# OpenEmbedded Build Instructions

Revision: 4  Published: UNPUBLISHED

**NOTE: This page will eventually be merged into `meta-ros/README.md`.**

These instructions are for building ROS 2 **crystal** using OpenEmbedded **thud** on Ubuntu 18.04.

## Build Environment Setup

- Setup **bitbake** and OE-Core using a separate disk for the Yocto build artifacts. Note that the upstream HEAD of the `[thud]`
  and `[1.40]` branches can be updated at any time.

    ``` sh
    # Prerequisites from https://www.yoctoproject.org/docs/2.6.1/mega-manual/mega-manual.html#ubuntu-packages
    sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib \
         build-essential chrpath socat cpio python python3 python3-pip python3-pexpect \
         xz-utils debianutils iputils-ping
    R=$PWD
    git clone -b 1.40 git://git.openembedded.org/bitbake
    git clone -b thud git://git.openembedded.org/openembedded-core
    mkdir -p <YOCTO-ARTIFACTS-DISK>/BUILD
    ln -s <YOCTO-ARTIFACTS-DISK>/BUILD build
    source openembedded-core/oe-init-build-env
    # Current directory is now <YOCTO-ARTIFACTS-DISK>/BUILD .
    mv conf $R/.
    ln -s $R/conf .
    cd $R
    ```

unzip socat python3-pip python3-pexpect xz-utils debianutils

locales
lsb-release
python2.7
python3-distutils
time

- Add this to the bottom of `conf/bblayers.conf`:

    ``` bitbake
    BBLAYERS_FETCH_DIR = "${COREBASE}/.."

    ROS_DISTRO = "crystal"
    ```

- Add the dependent layers from `LAYERDEPENDS_ros-layer` to `conf/bblayers.conf`:

    ``` sh
    bitbake-layers layerindex-fetch -b thud meta-python     # Satisfies the meta-oe layer dependency
    bitbake-layers layerindex-fetch -b rocko meta-qt5       # Provides Qt 5.9, which is the version provided by Ubuntu 18.04
    ```

    ``` sh
    bitbake-layers show-layers
    layer                 path                                      priority
    ==========================================================================
    meta                  <$R>/openembedded-core/meta               5
    meta-oe               <$R>/meta-openembedded/meta-oe            6
    meta-python           <$R>/meta-openembedded/meta-python        7
    meta-qt5              <$R>/meta-qt5                             7
    ```

- Fix up the checkouts of the repos (the `-b` flag to `bitbake-layers` is ineffectual):

    ``` sh
    cd meta-openembedded; git checkout thud; cd -
    cd meta-qt5; git checkout rocko; cd -
    ```

- Clone `lgsvl/meta-ros2[thud-superflore-crystal]` and add it to `BBLAYERS`:

    ``` sh
    git clone -b thud-superflore-crystal git@github.com:lgsvl/meta-ros2.git meta-ros
    bitbake-layers add-layer meta-ros
    ```

XXX branch in ros/meta-ros.git

  (Until the commits have been finalized and merged into `lgsvl/meta-ros2[thud-superflore-crystal]`, you should clone from
  the rebaseable branch `herb-kuta-lge/meta-ros2[r.hk/thud-superflore-crystal]`.)

- Add this to the bottom of `conf/local.conf`:

    ``` bitbake
    DISTRO = "${ROS_DISTRO_TYPE}"

    ROS_YOCTO_ARTIFACTS = "<YOCTO-ARTIFACTS-DISK>"

    # BUILDHISTORY_DIR is kept under TOPDIR

    DL_DIR = "${ROS_YOCTO_ARTIFACTS}/downloads"
    SSTATE_DIR = "${ROS_YOCTO_ARTIFACTS}/sstate-cache"

    MACHINE = "qemux86"

    PARALLEL_MAKE_pn-pcl = "-j <ROUND(<RAM-in-GB>/5)>"
    ```

## Build `core-image-ros-roscore`

``` sh
cd -P build; bitbake core-image-ros-roscore
```

## Build `core-image-ros-world`

``` sh
cd -P build; bitbake core-image-ros-world
```

## Building for Raspberry Pi
- Add the Raspberry Pi meta layer and switch it to the correct branch  (the `-b` flag to `bitbake-layers` is ineffectual):

    ``` sh
    bitbake-layers layerindex-fetch -b thud meta-raspberrypi
    cd meta-raspberrypi; git checkout thud; cd -
    ```

- Change the setting of `MACHINE` in `conf/local.conf` to `"raspberrypi3"`

## DISTRO_FEATURES

- `ros-implicit-workspace`

## webos OSE
- Setup **bitbake** and OE-Core using a separate disk for the Yocto build artifacts. XXX Note that the upstream HEAD of the `[thud]`
  and `[1.40]` branches can be updated at any time.

    ``` sh
    #  Additional prerequisities for webOS
    sudo apt-get install g++-multilib locales lsb-release python2.7 python3-distutils time
    sudo locale-gen en_US.utf8

    R=$PWD
    git clone --depth 1 -b 1.40 git://git.openembedded.org/bitbake
    git clone -b thud git://git.openembedded.org/openembedded-core
    # git clone --depth 1 -b jansa/thud git://git.openembedded.org/openembedded-core-contrib openembedded-core
    mkdir -p <YOCTO-ARTIFACTS-DISK>/BUILD
    ln -s <YOCTO-ARTIFACTS-DISK>/BUILD build
    source openembedded-core/oe-init-build-env
    # Current directory is now <YOCTO-ARTIFACTS-DISK>/BUILD .
    mv conf $R/.
    ln -s $R/conf .
    cd $R

    bitbake-layers layerindex-fetch -b thud meta-networking    # Satisfies the meta-oe, meta-python layer dependencies
    bitbake-layers layerindex-fetch -b thud meta-multimedia
    bitbake-layers layerindex-fetch -b thud meta-filesystems

    # Must be done before adding meta-webosose/meta-qt5-compat
    bitbake-layers layerindex-fetch -b rocko meta-qt5
    #git clone --depth 1 -b rocko git://github.com/meta-qt5/meta-qt5
    # bitbake-layers add-layer meta-qt5

    # Until the commits have been finalized and merged into `lgsvl/meta-ros2[thud-superflore-crystal]`, you should clone from
    # the rebaseable branch `herb-kuta-lge/meta-ros2[r.hk/thud-superflore-crystal]`.
    # git clone -b thud-superflore-crystal git@github.com:lgsvl/meta-ros2.git meta-ros
    git clone -b r.hk/thud-superflore-crystal git@github.com:herb-kuta-lge/meta-ros2.git meta-ros
    bitbake-layers add-layer meta-ros

    # webOS requires this
    bitbake-layers layerindex-fetch -b thud meta-gplv2

    # Must be added afterward meta-ros to override linux-raspberrypi version, undo PNBLACKLIST-s.
    git clone ssh://gpro.lge.com/webosose/meta-webosose # NOT PUBLIC
    git fetch origin refs/changes/26/219026/67  # cdc78e3
    git checkout -b gpvb/thud FETCH_HEAD  # XXXX
    bitbake-layers add-layer meta-webosose/meta-webos
    bitbake-layers add-layer meta-webosose/meta-webos-{raspberrypi,ros2}
    bitbake-layers add-layer meta-webosose/meta-qt5-compat

    bitbake-layers layerindex-fetch -b thud meta-raspberrypi
    ```

- Edit `conf/bblayers.conf` and move the entry for `openembedded-core/meta` to be the final item in `BBLAYERS`. Confirm that this
  has been done by issuing `bitbake-layers show-layers` and checking that the entry for `meta` is last:

    ``` sh
    $ bitbake-layers show-layers
    layer                   path                                      priority
    ==========================================================================
    meta-oe                 meta-openembedded/meta-oe                 6
    meta-python             meta-openembedded/meta-python             7
    meta-networking         meta-openembedded/meta-networking         5
    meta-multimedia         meta-openembedded/meta-multimedia         6
    meta-filesystems        meta-openembedded/meta-filesystems        6
    meta-qt5                meta-qt5                                  7
    meta-ros                meta-ros                                  7
    meta-gplv2              meta-gplv2                                1
    meta-webos              meta-webosose/meta-webos                  40
    meta-webos-raspberrypi  meta-webosose/meta-webos-raspberrypi      51
    meta-webos-ros2         meta-webosose/meta-webos-ros2             52
    meta-qt5-compat         meta-webosose/meta-qt5-compat             19
    meta-raspberrypi        meta-raspberrypi                          9
    meta                    openembedded-core/meta                    5
    ```

  Also, the entry for `meta-raspberrypi` must appear after that for `meta-webos-raspberrypi` and the one for `meta-ros` before the
  ones for `meta-webos-ros2` and `meta-webos-raspberrypi`.
- Fix up the checkouts of the repos (the `-b` flag to `bitbake-layers` is ineffectual):

    ``` sh
    cd meta-openembedded; git checkout thud; cd -
    # cd meta-qt5; git checkout thud; cd -
    cd meta-raspberrypi; git checkout thud; cd -
    cd meta-gplv2; git checkout thud; cd -
   ```

- Add this to the bottom of `conf/local.conf`:

    DISTRO = "webos"


## Change Log

### Revision 3
- Add a step to install the prerequisites.
- Add instructions to build for Raspberry Pi.
- Fix typo.

### Revision 2
- Drop setting `SSTATE_MIRRORS` because `meta-ros` adds global environment variables that invalidates even the shared state for
  native packages.
- Specify a `PARALLEL_MAKE_pn-pcl` setting so that building `pcl` doesn't take nearly 3 hours.
- Fix typos.

### Revision 1
- Initial publication.
