
Start bessd
<pre>
bin/bessd
</pre>

Connect to it using bessctl and run the following conf file.
<pre>
bin/bessctl.py
$ run conf/svh2vhs.ringo
</pre>


Below are the contents of ringo file to create 2 vhost-user ports on softnic named p0 and p1. This will create the following sockets respectively - `/tmp/sn_vhost_p0` and `/tmp/sn_vhost_p1`. These will be passed as arguments to `-chardev path` when the VM will be launched. Also created are source and sink module instances to generate and terminate traffic. The timestamp and measure module instances are used to measure the throughput.

<pre>
import time

vh0 = Port(driver='vhost_user',name='p0')
vh1 = Port(driver='vhost_user',name='p1')

p_out = PortOut(arg=vh0)
p_inc = PortInc(arg=vh1)

#go start the VM
time.sleep(120)

a = Source()
t = Timestamp()
m = Measure()
b = Sink()

a.connect(t).connect(p_out)
p_inc.connect(m).connect(b)
</pre>

Go start the VM as shown below.

<pre>
./qemu-system-x86_64 -enable-kvm -cpu host -m 1024M -smp 2,threads=1,sockets=1 \
-chardev socket,id=char0,path=/tmp/sn_vhost_p0 -netdev type=vhost-user,id=mynet0,chardev=char0,vhostforce -device virtio-net-pci,netdev=mynet0,mac=52:54:00:02:d9:00 \
-chardev socket,id=char1,path=/tmp/sn_vhost_p1 -netdev type=vhost-user,id=mynet1,chardev=char1,vhostforce -device virtio-net-pci,netdev=mynet1,mac=52:54:00:02:d9:01 \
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

Sample output from bessctl looks as shown below.

<pre>
$ monitor ports 
13:17:52.486762       INC     Mbps      Mpps   dropped          OUT     Mbps      Mpps   dropped
------------------------------------------------------------------------------------------------
p0/vhost_user                  0.0     0.000         0                6331.4     9.422     25721
p1/vhost_user               6282.7     9.349         0                   0.0     0.000         0
------------------------------------------------------------------------------------------------
Total                       6282.7     9.349         0                6331.4     9.422     25721
</pre>

To improve the forwarding performance, affinitize the QEMU vCPU used in L2FWD to one physical core on the host using taskset.

QEMU compatibility(with DPDK 2.0 vhost-lib): 
<pre>
2.2.1 Works
2.3.1 Untested
2.4.0 Does not work(when last checked)
</pre>