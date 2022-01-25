**Background**

I have 2 ZFS dataset: zroot and ztoor

I have default datastore named default on zroot, zfs:zroot/vms

I'd like to add an extra datastore named extra on ztoor, zfs:ztoor/data

**Get started**

`# vm datastore add extra zfs:ztoor/data`

`# vm datastore list`

`# vm create -d extra -t debian -s 512G VM02`

`# nano /data/VM02/VM02.conf`

`# vm install VM02 debian-11.2.0-amd64-netinst.iso`