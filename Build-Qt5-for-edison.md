Intel Edison runs on  daisy branch (1.6.1) of Yocto:
https://wiki.yoctoproject.org/wiki/Releases

* cd edison-src
* git clone -b daisy https://github.com/meta-qt5/meta-qt5.git
1. Edit yocto/build/conf/bblayers.conf to add the meta-qt5 layer at the end:
 ${BSPDIR}/sources/meta-qt5 \

* add a file qtbase_5.2.1.bbappend with content:
`PACKAGECONFIG += "gui sql-sqlite nofreetype noqpa"
PACKAGECONFIG[gui] = "-gui,-no-gui"
PACKAGECONFIG[eglfs] = "-eglfs,-no-eglfs"
PACKAGECONFIG[gif] = ",-no-gif"
PACKAGECONFIG[nofreetype] = "-no-freetype"
PACKAGECONFIG[noqpa] = "-no-qpa-platform-guard"
`
* bitbake qtbase