In terminal A, start up a container, note its `pid`, and exec into `bash` to check the interfaces

    $ docker run --name=test_container --tty=false -d --net=none image_name > /dev/null
    $ pid=`sudo docker inspect -f {{.State.Pid}} test_container`
    $ echo $pid
    174445
    $ sudo docker exec -i -t test_container bash 
    root@22ea9bc362da:/# ifconfig
    lo        Link encap:Local Loopback
              inet addr:127.0.0.1  Mask:255.0.0.0
              inet6 addr: ::1/128 Scope:Host
              UP LOOPBACK RUNNING  MTU:65536  Metric:1
              RX packets:0 errors:0 dropped:0 overruns:0 frame:0
              TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
              collisions:0 txqueuelen:0
              RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)

In terminal B run the BESS control shell and add a new port

    $ bessctrl
    localhost:10514 $ add port VPort vp1 container_pid=174445,name='test_container_eth0',ifname='eth0',ip_addr='192.168.10.1/24',mac_addr='02:00:00:00:00:02'

Back in terminal A, recheck the interfaces and confirm creation of `eth0`

    root@22ea9bc362da:/# ifconfig
    eth0      Link encap:Ethernet  HWaddr 02:00:00:00:00:02
              inet addr:192.168.10.1  Bcast:0.0.0.0  Mask:255.255.255.0
              inet6 addr: fe80::ff:fe00:2/64 Scope:Link
              UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
              RX packets:0 errors:0 dropped:0 overruns:0 frame:0
              TX packets:6 errors:0 dropped:0 overruns:0 carrier:0
              collisions:0 txqueuelen:0
              RX bytes:0 (0.0 B)  TX bytes:508 (508.0 B)

    lo        Link encap:Local Loopback
              inet addr:127.0.0.1  Mask:255.0.0.0
              inet6 addr: ::1/128 Scope:Host
              UP LOOPBACK RUNNING  MTU:65536  Metric:1
              RX packets:0 errors:0 dropped:0 overruns:0 frame:0
              TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
              collisions:0 txqueuelen:0
              RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)



***


To build the idle image

    $ git clone https://github.com/joshreich/idle_container.git 
    $ cd idle_container
    $ make
    $ sudo docker build -t idle .
