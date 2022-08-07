pkg update && pkg upgrade

pkg install nano wget

echo '' > /etc/motd.template

nano /etc/motd.template

nano /etc/rc.conf

nano /etc/resolv.conf

nameserver 8.8.8.8

nameserver 2001:4860:4860::8888

mkdir -p /usr/local/etc/pkg/repos && cd /usr/local/etc/pkg/repos

wget https://raw.githubusercontent.com/bshanh/freebsd/main/FreeBSD.conf

+ pkg update && pkg upgrade

+ freebsd-update fetch install

pkg install wget curl ca_root_nss logrotate htop zip unzip smartmontools fio

pkg install nsd nginx php81 php81-sqlite3 php81-bcmath php81-calendar php81-curl php81-exif php81-filter php81-gd php81-mbstring

pkg install php81-mysqli php81-session php81-iconv php81-xml

(No packages available to install matching 'php81-openssl' have been found in the repositories)

pkg install py39-certbot

pkg install nsd nginx php81 php81-sqlite3 php81-bcmath php81-calendar php81-curl php81-exif php81-filter php81-gd php81-mbstring

pkg install php81-mysqli php81-session php81-iconv php81-xml 

In order to automatically renew the certificates, add this line to /etc/periodic.conf:
                                                                                                                                                                                                                                weekly_certbot_enable="YES"
                                                                                                                                                                                                           More config details in the certbot periodic script:
                                                                                                                                                                                            /usr/local/etc/periodic/weekly/500.certbot-3.9

sysrc nginx_enable="YES"

sysrc php_fpm_enable="YES"

*************************************************

pkg install vm-bhyve bhyve-firmware grub2-bhyve tmux

(pkg install edk2-bhyve uefi-edk2-bhyve-csm)

zfs create zroot/vms

zfs set mountpoint=/vms zroot/vms

sysrc vm_enable="YES"

sysrc vm_dir="zfs:zroot/vms"

vm init

ifconfig

vm switch create public

vm switch add public ix0

(vm switch address public 192.168.141.1/24)

nano /vms/.config/system.conf

console="tmux"

************************************

gpart create -s GPT ada2

gpart add -t freebsd-zfs -a 1M ada2

gpart create -s GPT ada3

gpart add -t freebsd-zfs -a 1M ada3

zpool create ztoor mirror ada2p1 ada3p1

zfs create ztoor/data

zfs set mountpoint=/data ztoor/data

********************

adduser

******

crontab -e

0 0 * * * /usr/local/sbin/logrotate /usr/local/etc/logrotate.conf

crontab -l

*****

ntpd_enable="YES"

ntpdate_enable="YES"

****