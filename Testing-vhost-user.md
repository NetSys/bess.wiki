Assumption for this example - 2 Phy ports are bound to DPDK
Start bessd
<pre>
bin/bessd
</pre>

Connect to it using bessctl and run the following conf file.
<pre>
bin/bessctl.py
$ add port PMD phy0 port_id=0
$ add port PMD phy1 port_id=1

$ add port vhost_user vh0
$ add port vhost_user vh1

$ add module PortInc pi0 {"port":"phy0"}
$ add module PortInc pi1 {"port":"phy1"}

$ add module PortOut po0 {"port":"phy0"}
$ add module PortOut po1 {"port":"phy1"}

$ add module PortInc pi2 {"port":"vh0"}
$ add module PortInc pi3 {"port":"vh1"}

$ add module PortOut po2 {"port":"vh0"}
$ add module PortOut po3 {"port":"vh1"}

$ add connection pi0 po2
$ add connection pi2 po0

$ add connection pi1 po3
$ add connection pi3 po1

show pipeline
</pre>


This will create the following sockets respectively - `/tmp/sn_vhost_vh0` and `/tmp/sn_vhost_vh1`. These will be passed as arguments to `-chardev path` when the VM will be launched.

<pre>
./qemu-system-x86_64 -enable-kvm -cpu host -m 1024M -smp 2,threads=1,sockets=1 \
-chardev socket,id=char0,path=/tmp/sn_vhost_vh0 -netdev type=vhost-user,id=mynet0,chardev=char0,vhostforce -device virtio-net-pci,netdev=mynet0,mac=52:54:00:02:d9:00 \
-chardev socket,id=char1,path=/tmp/sn_vhost_vh1 -netdev type=vhost-user,id=mynet1,chardev=char1,vhostforce -device virtio-net-pci,netdev=mynet1,mac=52:54:00:02:d9:01 \
-object memory-backend-file,id=mem,size=1024M,mem-path=/mnt/huge,share=on -numa node,memdev=mem -mem-prealloc -net user,hostfwd=tcp::10022-:22 -net nic /path/to/image
</pre>

The VM is accessible @localhost:10022. Login

Once in the VM run the following commands to setup hugepages,DPDK and run L2FWD

<pre>
cd /usr/src/dpdk
sysctl vm.nr_hugepages=256
mkdir -p /dev/hugepages
mount -t hugetlbfs nodev /dev/hugepages

modprobe uio
insmod x86_64-native-linuxapp-gcc/kmod/igb_uio.ko
./tools/dpdk_nic_bind.py --status

./tools/dpdk_nic_bind.py -b igb_uio 00:04.0 00:05.0
./tools/dpdk_nic_bind.py --status

cd examples/l2fwd
./build/l2fwd -c 0x2 -n4 -- -q 2 -p 0x3
</pre>

use `monitor ports` from bessctl to look at the stats.

To improve the forwarding performance, affinitize the QEMU vCPU used in L2FWD to one physical core on the host using taskset.

QEMU compatibility(with DPDK 2.0 vhost-lib): 
<pre>
2.2.1 Works
2.3.1 Untested
2.4.0 Does not work(when last checked)
</pre>