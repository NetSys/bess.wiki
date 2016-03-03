In terminal A, run the BESS control shell and add a new port

    $ bessctrl
    localhost:10514 $ add port vhost_user p0 

This will create a BESS port which is exposed through `/tmp/sn_vhost_p0`

In terminal B, launch the VM using `qemu`

    $ sudo qemu-system-x86_64 -enable-kvm -cpu host -m 1024M -smp 2,threads=1,sockets=1 -chardev socket,id=char0,path=/tmp/sn_vhost_p0 -netdev type=vhost-user,id=mynet0,chardev=char0,vhostforce -device virtio-net-pci,netdev=mynet0,mac=52:54:00:02:d9:00 -object memory-backend-file,id=mem,size=1024M,mem-path=/mnt/huge,share=on -numa node,memdev=mem -mem-prealloc -net user,hostfwd=tcp::10022-:22 -net nic /path/to/image
