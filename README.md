### Default MOTD messages are displayed from 
/run/motd.dynamic

### We can configure MOTD in file:

/etc/pam.d/login

### For ssh MOTD:

/etc/pam.d/sshd

### Default configuration is fine, we are not going to modify anything

### Note, that default MOTD scripts are in 
cd /etc/update-motd.d

### So we can get rid of some unnecessary messages like this:
sudo mv /etc/update-motd.d/00-header /etc/update-motd.d/00-header.bak

### And place there our custom config file which name starts with some priority number

touch 99-custom

### Now we have to copy there our config and we can see the changes on next ssh login
