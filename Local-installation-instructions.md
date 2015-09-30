
## Linux based

### ArchLinux

ArchLinux has up-to-date packages, so it should be as simple as:

`sudo pacman -S git vagrant virtualbox`

Make sure you have all of the VirtualBox kernel modules loaded with:

`sudo modprobe vboxdrv vboxnetadp vboxnetflt vboxpci && sudo vboxreload `


### Ubuntu

####Install Virtualbox 

Instructions from: https://help.ubuntu.com/community/VirtualBox/Installation

`sudo sh -c "echo 'deb http://download.virtualbox.org/virtualbox/debian '$(lsb_release -cs)' contrib non-free' > /etc/apt/sources.list.d/virtualbox.list" && wget -q http://download.virtualbox.org/virtualbox/debian/oracle_vbox.asc -O- | sudo apt-key add - && sudo apt-get update && sudo apt-get install -y virtualbox-5.0`

####Install up-to-date Vagrant 

`wget https://dl.bintray.com/mitchellh/vagrant/vagrant_1.7.4_x86_64.deb -O /tmp/vagrant.deb`
`sudo dpkg -i /tmp/vagrant.deb`




## MacOS


## Windows