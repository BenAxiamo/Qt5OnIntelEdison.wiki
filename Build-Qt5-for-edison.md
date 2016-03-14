* cd edison-src
* git clone https://github.com/meta-qt5/meta-qt5.git
1. Edit yocto/build/conf/bblayers.conf to add the meta-qt5 layer at the end:
 ${BSPDIR}/sources/meta-qt5 \