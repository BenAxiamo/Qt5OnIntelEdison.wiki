Intel Edison runs on  daisy branch (1.6.1) of Yocto:
https://wiki.yoctoproject.org/wiki/Releases

* cd edison-src
* git clone -b daisy https://github.com/meta-qt5/meta-qt5.git
1. Edit yocto/build/conf/bblayers.conf to add the meta-qt5 layer at the end:
 ${BSPDIR}/sources/meta-qt5 \

add a file qtbase_5.2.1.bbappend with content:
PACKAGECONFIG[noqpa] = "-no-qpa-platform-guard"