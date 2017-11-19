mkdir -p ~/projects/ujet
cd ~/projects/ujet
git clone https://<user>@bitbucket.org/behlingc/boot2qt.git # need to enter password afterwards
mkdir -p  ~/projects/ujet/apalis-imx6
cd ~/projects/ujet/apalis-imx6
### ~/projects/ujet/boot2qt/b2qt-init-build-env init --device apalis-imx6
### export MACHINE=apalis-imx6
### source ./setup-environment.sh
### bitbake linux-toradex -c patch
### cd tmp/work-shared/apalis-imx6/kernel-source
### quilt applied
### quilt new add-support-for-auo-g070vw01.patch # update the file "Display name, clock frequency, display canal(3*6 = 18), ..."
### ls patches
### cd patches/
### cp add-support-for-auo-g070vw01.patch ~/project/ujet2/boot2qt/meta-ujet/recipes-kernel/linux/linux-toradex-4.1-2.0.x/apalis-imx6/
### cd ~/project/ujet/boot2qt/meta-ujet/recipes-kernel/linux
### nano linux-toradex_4.1-2.0.x.bb
### add the patch file "file://add-support-for-auo-g070vw01.patch \" in linux-toradex_4.1-2.0.x.bb
### bitbake linux-toradex -c clean
### bitbake linux-toradex -c patch