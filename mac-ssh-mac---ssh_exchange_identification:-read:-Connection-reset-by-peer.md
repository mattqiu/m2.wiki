https://totoshko88.wordpress.com/2018/04/20/macos-ssh-not-working-after-update/


After upgrading the server to version 10.13.2 we faced with the next issue during connecting by the ssh

$ ssh jenkins@hostname.com 
ssh_exchange_identification: read: Connection reset by peer
After enable verbose mode

$ ssh jenkins@hostname.com -v 
OpenSSH_7.2p2 Ubuntu-4ubuntu2.4, OpenSSL 1.0.2g 1 Mar 2016 
debug1: Reading configuration data /etc/ssh/ssh_config 
debug1: /etc/ssh/ssh_config line 19: Applying options for * 
debug1: Connecting to hostname.com [10.6.128.33] port 22. 
debug1: Connection established. 
debug1: identity file /home/anton/.ssh/id_rsa type 1 
debug1: key_load_public: No such file or directory 
debug1: identity file /home/anton/.ssh/id_rsa-cert type -1 
debug1: key_load_public: No such file or directory 
debug1: identity file /home/anton/.ssh/id_dsa type -1 
debug1: key_load_public: No such file or directory 
debug1: identity file /home/anton/.ssh/id_dsa-cert type -1 
debug1: key_load_public: No such file or directory 
debug1: identity file /home/anton/.ssh/id_ecdsa type -1 
debug1: key_load_public: No such file or directory 
debug1: identity file /home/anton/.ssh/id_ecdsa-cert type -1 
debug1: key_load_public: No such file or directory 
debug1: identity file /home/anton/.ssh/id_ed25519 type -1 
debug1: key_load_public: No such file or directory 
debug1: identity file /home/anton/.ssh/id_ed25519-cert type -1 
debug1: Enabling compatibility mode for protocol 2.0 
debug1: Local version string SSH-2.0-OpenSSH_7.2p2 Ubuntu-4ubuntu2.4 
ssh_exchange_identification: read: Connection reset by peer
To check issue I connected to the server by VNC check the connection.
All connections failed with code 255

cat /var/log/system.log | grep sshd
Apr 20 04:01:47 hostname com.apple.xpc.launchd[1] (com.openssh.sshd.709AEA04-0AE3-4408-B271-61FE852ABD74[3460]): Service exited with abnormal code: 255.
and found that server cannot run properly

sudo /usr/sbin/sshd -p 8022
/var/empty must be owned by root and not group or world-writable.
the fix:

ls -ld /var/empty
sudo chown root /var/empty
sudo chgrp -r wheel /var/empty
sudo chmod go-w /var/empty
Then restart the ssh server

sudo launchctl stop com.openssh.sshd
sudo launchctl start com.openssh.sshd
And check again

sudo /usr/sbin/sshd -p 8022
Selection_299

Comment the pain full line

sudo sed -i '123 s/^/#/' /etc/ssh/sshd_config
Selection_300

sudo launchctl stop com.openssh.sshd
sudo launchctl start com.openssh.sshd
And check that the server is up and running

sudo launchctl list | grep -i openssh
617 0 com.openssh.sshd.DF8D6471-6235-40AF-978D-209C77B3D794
650 0 com.openssh.sshd.BBB408FD-96BB-4257-B94F-7B4E28E0F322
- 0 com.openssh.sshd
Helpfully