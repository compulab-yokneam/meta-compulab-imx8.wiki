

# Introduction
`meta-compulab-imx8` is a set of `Yocto Build Environment` recipes and configuration files that allows to create 
`CompuLab Yocto Images` for CL-SOM-iMX8

* Supported Yocto NXP Releases: `imx-linux-morty`
* Supported CompuLab Machines: `cl-som-imx8`

# NXP Resources
This document is a brief instruction based on the official NXP documentation:
[L4.9.51_8MQ_GA_LINUX_DOCS](https://www.nxp.com/webapp/Download?colCode=L4.9.51_8MQ_GA_LINUX_DOCS)

:warning: Please note that NXP login is required in order to access the link above

## Prepare Build Machine
* Make sure that you are using one of supported Linux distributions: [Linux Distributions List](http://www.yoctoproject.org/docs/current/yocto-project-qs/yocto-project-qs.html#the-linux-distro)
* Install all required packages as detailed at [Packages List](http://www.yoctoproject.org/docs/current/yocto-project-qs/yocto-project-qs.html#packages)
* Refer to [Yocto Project Quick Start](http://www.yoctoproject.org/docs/current/yocto-project-qs/yocto-project-qs.html) for additional details.

## Prepare BSP Environment
### Install Google `repo` command:
<pre>
mkdir ~/bin
curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
chmod a+x ~/bin/repo
export PATH=${PATH}:~/bin
</pre>

### Download the NXP BSP source:
<pre>
mkdir fsl-release-bsp
cd fsl-release-bsp
repo init -u https://source.codeaurora.org/external/imx/imx-manifest -b imx-linux-morty -m imx-4.9.51-8mq_ga.xml
repo sync
</pre>

### Clone `meta-compulab` and `meta-compulab-imx8` layers:
<pre>
git clone -b devel_ga https://github.com/compulab-yokneam/meta-compulab sources/meta-compulab
git clone -b devel_ga https://github.com/compulab-yokneam/meta-compulab-imx8 sources/meta-compulab-imx8
</pre>

## Build Procedure
### Set the required machine: `cl-som-imx8`
<pre>
export MACHINE=cl-som-imx8
</pre>
### Select the required distro: `x11 | fb | xwayland | wayland`
<pre>
export DISTRO=fsl-imx-x11
or
export DISTRO=fsl-imx-fb
or
export DISTRO=fsl-imx-xwayland
or
export DISTRO=fsl-imx-wayland
</pre>

### Create Build Environment
#### Issue `NXP` Setup Script
<pre>
source fsl-setup-release.sh -b build-${MACHINE}-${DISTRO}
</pre>

#### Issue `CompuLab` Setup Scripts
<pre>
source ../sources/meta-compulab/bb-tools/setup-compulab-env
source ../sources/meta-compulab-imx8/bb-tools/setup-compulab-env
</pre>

### Build Instruction
Select the desired image: `fsl-image-validation-imx | fsl-image-qt5-validation-imx | compulab-image-xfce`
<pre>
export IMAGE=fsl-image-validation-imx
or
export IMAGE=fsl-image-qt5-validation-imx
or
export IMAGE=compulab-image-xfce
</pre>

#### Build Yocto image
<pre>
bitbake ${IMAGE}
</pre>

#### Build kernel only
<pre>
bitbake linux-imx
</pre>

#### Build U-Boot only
<pre>
bitbake imx-boot
</pre>

Proceed to [[How To Create a Bootable SD card|02. How To Create a Bootable SD card]]