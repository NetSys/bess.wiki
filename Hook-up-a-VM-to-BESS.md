First, run the BESS control shell and add a new PMD port:
```
$ bessctl
localhost:10514 $ add port PMDPort p0 vdev='eth_vhost_0,iface=/tmp/vhost_user0'
```

This will create a BESS port which is exposed through a domain socket `/tmp/vhost_user0`. Then launch the VM using `qemu`:
```
$ qemu-system-x86_64 -enable-kvm -cpu host -smp 2 -m 4096 \
  -object memory-backend-file,id=ram,size=4096M,mem-path=/dev/hugepages,share=on \
  -numa node,memdev=ram -mem-prealloc \
  -vnc 127.0.0.1:0 -k en-us \
  -snapshot perf_vm.qcow2 \
  -chardev socket,id=char0,path=/tmp/vhost_user0 \
  -netdev type=vhost-user,id=vhu0,chardev=char0 \
  -device virtio-net-pci,netdev=vhu0,id=net0,csum=off,gso=off,guest_tso4=off,guest_tso6=off,guest_ecn=off,mrg_rxbuf=off \
  <path to disk image>
```