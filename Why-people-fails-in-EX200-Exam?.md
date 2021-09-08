# EX200 Dumps:

Rehashed information RedHat <b><a href="https://www.examsforsure.com/redhat/ex200-dumps.html"> EX200 Dumps PDF</a></b> Material gives an absolutely once-over of each piece of your Test plan. With this short assessment approach, you'll finish your Test inside the standard undertaking and may get good grades even past your normal results. This sharp embellishment is constantly downloaded from Examsforsure.com with a free demo structure which will offer you a view about the overall practice. you'll without a really supervisor stretch endeavor the totally out of the proposing inside the last Test of the year on the off chance that you on a particularly fundamental level more, In the event that you as shown by a general point of view discovered the chance to pass RedHat EX200 Dumps with absolutely first endeavor pleasingly, you'll download EX200 Exam Questions from Examsforsure.com this Test is open in PDF Setup to vitalize you're taking a gander at and getting limits.

## Questions# 01:

Create a volume group, and set 8M as extend. Divided a volume group containing 50 extends on volume group lv (lvshare), make it as ext4 file system, and mounted automatically under /mnt/data. And the size of the floating range should set between 380M and 400M.

### Answer: # fdisk

# partprobe
# pvcreate /dev/vda6
# vgcreate -s 8M vg1 /dev/vda6 -s
# lvcreate -n lvshare -l 50 vg1 -l
# mkfs.ext4 /dev/vg1/lvshare
# mkdir -p /mnt/data
# vim /etc/fstab
/dev/vg1/lvshare /mnt/data ext4 defaults 0 0
# mount -a
# df -h


## Questions# 02:

Download ftp://192.168.0.254/pub/boot.iso to /root, and mounted automatically under /media/cdrom and which take effect automatically at boot-start.

### Answer: # cd /root; wget ftp://192.168.0.254/pub/boot.iso

# mkdir -p /media/cdrom
# vim /etc/fstab
/root/boot.iso /media/cdrom iso9660 defaults,loop 0 0
# mount -a
mount [-t vfstype] [-o options] device dir


## Questions# 03:

Configure a task: plan to run echo hello command at 14:23 every day.

### Answer: # which echo

# crontab -e
23 14 * * * /bin/echo hello
# crontab -l (Verify) 


## Questions# 04:

Configure a task: plan to run echo "file" command at 14:23 every day.

### Answer: (a) Created as administrator

# crontab -u natasha -e
23 14 * * * /bin/echo "file"
(b)Created as natasha
# su - natasha
$ crontab -e
23 14 * * * /bin/echo "file"


## Questions# 05:

Configure the verification mode of your host account and the password as LDAP. And it can ldapuser40. The password is set as "password". And the certificate login successfully
through can be downloaded from http://ip/dir/ldap.crt. After the user logs on , the user has no host directory unless you configure the autofs in the following questions.

### Answer: system-config-authentication

LDAP Server: ldap//instructor.example.com (In domain form, not write IP)
OR
# yum groupinstall directory-client (1.krb5-workstation 2.pam-krb5 3.sssd)
# system-config-authentication
1.User Account Database: LDAP
2.LDAP Search Base DN: dc=example,dc=com
3.LDAP Server: ldap://instructor.example.com (In domain form, not write IP) 4.Download CA Certificate
5.Authentication Method: LDAP password
6.Apply getent passwd ldapuser40


## Questions# 06:

Copy /etc/fstab to /var/tmp name admin, the user1 could read, write and modify it, while user2 without any permission.

### Answer: # cp /etc/fstab /var/tmp/

# chgrp admin /var/tmp/fstab
# setfacl -m u:user1:rwx /var/tmp/fstab
# setfacl -m u:user2:--- /var/tmp/fstab
# ls -l
-rw-rw-r--+ 1 root admin 685 Nov 10 15:29 /var/tmp/fstab

## For More Details:
https://www.examsforsure.com/redhat/ex200-dumps.html 
## To Download more RedHat Exam:
https://www.examsforsure.com/redhat.html

