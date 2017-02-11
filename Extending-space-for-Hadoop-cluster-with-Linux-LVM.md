Once research computing has added a new disk to your node, list the disks with `fdisk -l` to find its location in `/dev/`.

Assuming that the new disk is in `/dev/sdc` then run:

```
fdisk /dev/sdc
```

And 

1. select “add new partition” (option `n`)
1. select “primary partition”
1. select “1 partition”
1. select first to last sections (default values if using all disk)
1. select change the partition's system id (option `t`) type of partition: Linux LVM (option 8e)
1. write partition table with “w”

check that it created it successfully:

```
fdisk -l
```

and create the "physical volume" with a name such as `sdc1`:

```
pvcreate /dev/sdc1
```

Add the PV disk to volume group (you can list volume groups by using `vgdisplay`):

```
vgextend ist-deacuna-s2-vg /dev/sdc1
```

extend it by using the appropriate size. In this case, we are adding 2 terabytes.

```
lvextend -L+1.9T /dev/ist-deacuna-s2-vg/root
```

And finally, we resize the file system of our interest:

```
resize2fs /dev/ist-deacuna-s2-vg/root
```