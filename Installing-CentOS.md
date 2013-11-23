### Installing CentOS  
  

> **Creating a Distro Object**
   
The easiest way to add a distribution record, a "distro", to the cobbler configuration is to mount the media and extract its content using the `cobbler import` command.

To add the CentOS installation tree, mount the installation media and extract its content:
   

    # mount /dev/cdrom /media
    # cobbler import --path=/media --arch=x86_64 --name=CentOS-6.4
   
Cobbler now copies the media content to the filesystem. It can take a while to complete.

Check the result with the following command:
   
    # cobbler distro report
    Name                           : CentOS-6.4-x86_64
    Architecture                   : x86_64
    TFTP Boot Files                : {}
    Breed                          : redhat
    Comment                        :
    Fetchable Files                : {}
    Initrd                         : /var/www/cobbler/ks_mirror/CentOS-6.4-x86_64/images/pxeboot/initrd.img
    Kernel                         : /var/www/cobbler/ks_mirror/CentOS-6.4-x86_64/images/pxeboot/vmlinuz
    Kernel Options                 : {}
    Kernel Options (Post Install)  : {}
    Kickstart Metadata             : {'tree': 'http://@@http_server@@/cblr/links/CentOS-6.4-x86_64'}
    Management Classes             : []
    OS Version                     : rhel6
    Owners                         : ['admin']
    Red Hat Management Key         : <<inherit>>
    Red Hat Management Server      : <<inherit>>
    Template Files                 : {}


    





