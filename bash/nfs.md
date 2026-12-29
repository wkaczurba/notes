# NFS sharing on ubuntu

Links:
 - https://ubuntu.com/server/docs/service-nfs

 Installation:
  `sudo apt install nfs-kernel-server`

Running:
  `sudo systemctl start nfs-kernel-server.service`

Config - default:

/etc/exports
```
# /etc/exports: the access control list for filesystems which may be exported
#		to NFS clients.  See exports(5).
#
# Example for NFSv2 and NFSv3:
# /srv/homes       hostname1(rw,sync,no_subtree_check) hostname2(ro,sync,no_subtree_check)
#
# Example for NFSv4:
# /srv/nfs4        gss/krb5i(rw,sync,fsid=0,crossmnt,no_subtree_check)
# /srv/nfs4/homes  gss/krb5i(rw,sync,no_subtree_check)
#
```

Adding new entry:

sudo echo '/scratch *(rw,async,no_subtree_check,no_root_squash)' >> /etc/exports

Reapplying new config:

sudo exportfs -a

# NFS Client:

-> https://ubuntu.com/server/docs/service-nfs

sudo apt install nfs-common
sudo mkdir ... 
mount IP-or-DNS:/scratch /...DIR..