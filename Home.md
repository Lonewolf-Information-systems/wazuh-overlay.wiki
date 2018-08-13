Welcome to the wazuh-overlay wiki!

Installing the overlay into Gentoo 

* can copy the wazuh into /etc/portage/repos.conf/ ie 

ROOT@#   `(mkdir -p /etc/portage/repos.conf/ && cd /etc/portage/repos.conf/ && wget https://raw.githubusercontent.com/Lonewolf-Information-systems/wazuh-overlay/master/wazuh.conf)` 

also useful if doing Gentoo Builds or in Docker containers  
 _can copy paste commands for one shot..._

*  Install via [Eselect-Repository](https://wiki.gentoo.org/wiki/Eselect/Repository) 

' eselect repository add wazuh git https://github.com/Lonewolf-Information-systems/wazuh-overlay.git ` 

* use the deprecated layman , still useful/user fave... 

`layman -f -a wazuh -o https://raw.githubusercontent.com/Lonewolf-Information-systems/wazuh-overlay/master/overlay.xml` , 

simple layman -S to sync repo/s 



