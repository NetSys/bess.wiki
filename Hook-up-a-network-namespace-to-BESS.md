### Start Namespace
In terminal A, start up a network namespace, exec a process, note its `pid`, and exec into `bash` to check the interfaces

    $ sudo ip netns add test_namespace
    $ sudo ip netns exec test_namespace sleep 1000000 &
    $ sudo ip netns pids test_namespace
    174939
    $ sudo nsenter -n -t 174939 bash 
    # ifconfig
    lo        Link encap:Local Loopback
              LOOPBACK  MTU:65536  Metric:1
              RX packets:0 errors:0 dropped:0 overruns:0 frame:0
              TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
              collisions:0 txqueuelen:0
              RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)


### Add BESS Port
In terminal B run the BESS control shell and add a new port

    $ bessctrl
    localhost:10514 $ add port VPort vp1 container_pid=174939,name='test_namespace_eth0',ifname='eth0',ip_addr='192.168.10.1/24',mac_addr='02:00:00:00:00:02'

Back in terminal A, recheck the interfaces and confirm creation of `eth0`

    # ifconfig -a
    eth0      Link encap:Ethernet  HWaddr 02:00:00:00:00:02  
              inet addr:192.168.10.1  Bcast:0.0.0.0  Mask:255.255.255.0
              inet6 addr: fe80::ff:fe00:2/64 Scope:Link
              UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
              RX packets:0 errors:0 dropped:0 overruns:0 frame:0
              TX packets:8 errors:0 dropped:0 overruns:0 carrier:0
              collisions:0 txqueuelen:0
              RX bytes:0 (0.0 B)  TX bytes:648 (648.0 B)

    lo        Link encap:Local Loopback
              LOOPBACK  MTU:65536  Metric:1
              RX packets:0 errors:0 dropped:0 overruns:0 frame:0
              TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
              collisions:0 txqueuelen:0
              RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)
