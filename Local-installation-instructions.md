
## Linux based

### ArchLinux

ArchLinux has up-to-date packages, so it should be as simple as:

`sudo pacman -S git vagrant virtualbox`

Make sure you have all of the VirtualBox kernel modules loaded with:

`sudo modprobe vboxdrv vboxnetadp vboxnetflt vboxpci && sudo vboxreload `


### Ubuntu

####Install git
`sudo apt-get install git`

####Install Virtualbox 

Instructions from: https://help.ubuntu.com/community/VirtualBox/Installation

`sudo sh -c "echo 'deb http://download.virtualbox.org/virtualbox/debian '$(lsb_release -cs)' contrib non-free' > /etc/apt/sources.list.d/virtualbox.list" && wget -q http://download.virtualbox.org/virtualbox/debian/oracle_vbox.asc -O- | sudo apt-key add - && sudo apt-get update && sudo apt-get install -y virtualbox-5.0`

In some systems VirtualBox kernel modules cannot be installed. You can run:
`sudo /etc/init.d/vboxdrv setup`
To reinstall or check for errors such as missing kernel headers (it will tell you the headers package name).

 to check for errors:
####Install up-to-date Vagrant 

`wget https://dl.bintray.com/mitchellh/vagrant/vagrant_1.7.4_x86_64.deb -O /tmp/vagrant.deb`
`sudo dpkg -i /tmp/vagrant.deb`




## MacOS

In MacOS, you need to manually enable the HOST_ONLY NETWORKING from the VirtualBox GUI

In case of problems, first try restarting VirtualBox

`sudo /Library/Application\ Support/VirtualBox/LaunchDaemons/VirtualBoxStartup.sh restart`

## Windows

In Windows you need to manually enable the HOST_ONLY NETWORKING from the VirtualBox GUI