1. Run the following command to update download github:
> mkdir -p ~/projects/ujet
cd ~/projects/ujet
git clone https://<user>@bitbucket.org/behlingc/boot2qt.git # need to enter password afterwards
mkdir -p  ~/projects/ujet/apalis-imx6
cd ~/projects/ujet/apalis-imx6
~/projects/ujet/boot2qt/b2qt-init-build-env init --device apalis-imx6
export MACHINE=apalis-imx6
source ./setup-environment.sh
bitbake linux-toradex -c patch
cd tmp/work-shared/apalis-imx6/kernel-source
    mkdir -p ~/projects/ujet
cd ~/projects/ujet
git clone https://<user>@bitbucket.org/behlingc/boot2qt.git # need to enter password afterwards
mkdir -p  ~/projects/ujet/apalis-imx6
cd ~/projects/ujet/apalis-imx6
~/projects/ujet/boot2qt/b2qt-init-build-env init --device apalis-imx6
export MACHINE=apalis-imx6
source ./setup-environment.sh
bitbake linux-toradex -c patch
cd tmp/work-shared/apalis-imx6/kernel-source

