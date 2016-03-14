Follow the instruction from http://www.intel.com/content/dam/support/us/en/documents/edison/sb/edisonbsp_ug_331188007.pdf

* `wget https://downloadmirror.intel.com/24910/eng/edison-src-ww18-15.tgz`
* `tar -xvf edison-src-ww18-15.tgz `
* `mkdir build`
* `mkdir build/bitbake_download_dir`
* `mkdir build/bitbake_sstate_dir`
* `cd edison-src/`
* `./meta-intel-edison/setup.sh --dl_dir=../build/bitbake_download_dir --sstate_dir=../build/bitbake_sstate_dir`

* source poky/oe-init-build-env
* bitbake edison-image
