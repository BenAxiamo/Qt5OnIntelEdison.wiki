Intel Edison runs on  daisy branch (1.6.1) of Yocto:
https://wiki.yoctoproject.org/wiki/Releases

* cd edison-src
* git clone -b daisy https://github.com/meta-qt5/meta-qt5.git
1. Edit yocto/build/conf/bblayers.conf to add the meta-qt5 layer at the end:
 ${BSPDIR}/sources/meta-qt5 \

edit meta-qt5/recipes-qt/qt5/qtmultimedia_git.bb
before:

EXTRA_QMAKEVARS_PRE += "${@bb.utils.contains('PACKAGECONFIG', 'gstreamer gstreamer010', '', 'CONFIG+=done_config_gstreamer', d)}"

after:
EXTRA_QMAKEVARS_PRE += "${@bb.utils.contains('PACKAGECONFIG', 'gstreamer gstreamer010', '', 'CONFIG+=done_config_gstreamer', d)}"