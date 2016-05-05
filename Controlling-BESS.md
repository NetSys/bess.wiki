BESS provides several mechanisms to control its internal behavior
* [CLI](https://github.com/NetSys/bess/wiki/Controlling-BESS#cli)
* [Scripting](https://github.com/NetSys/bess/wiki/Controlling-BESS#scripting)
* [API](https://github.com/NetSys/bess/wiki/Controlling-BESS#api)


## CLI
To launch the BESS CLI

    $ bess/bin/bessctl
    Type "help" for more information.
    localhost:10514 $ 

Typing "help" will display information on the available commands.
There are several categories of commands:
* `utility`: `help`, `quit`, `history`
* `daemon` --- interact w/ the BESS daemon: e.g., `connect`, `disconnect`, `start`, `stop`, `reset`
* `run` --- invoke a BESS configuration
* `add`/`delete` --- a port, module, or connection
* `show` --- output cumulative information on `pipeline`, `port`, `module`, etc.
* `monitor` --- output current information, repeated at a one second interval
* `tcpdump` --- inspect packetized traffic passing through a given module's output gate (`ogate`)

---

## Connecting two endpoints

Follow the instructions to launch one [network namespace](https://github.com/NetSys/bess/wiki/Hook-up-a-network-namespace-to-BESS) `N` and one [docker container](https://github.com/NetSys/bess/wiki/Hook-up-a-container-to-BESS) `C`

![](https://github.com/NetSys/bess/blob/develop/docs/images/controlling_BESS/A.PNG)

 and [create](https://github.com/NetSys/bess/wiki/Hook-up-a-network-namespace-to-BESS#add-bess-port) BESS ports for each (named `np` and `cp` respectively).  

![](https://github.com/NetSys/bess/blob/develop/docs/images/controlling_BESS/B.PNG)


Then type `show port` to see both ports.

    localhost:10514 $ show port
      np/VPort
        Incoming (external -> BESS):
          packets: 0
          dropped: 0
          bytes  : 0
        Outgoing (BESS -> external):
          packets: 0
          dropped: 0
          bytes  : 0
      cp/VPort
        Incoming (external -> BESS):
          packets: 0
          dropped: 0
          bytes  : 0
        Outgoing (BESS -> external):
          packets: 0
          dropped: 0
          bytes  : 0

As discussed in the [module documentation](https://github.com/NetSys/bess/blob/develop/docs/module_details.md), BESS will process each packet according to a pipeline specified as a directed graph connecting modules, where each module defines one logical processing step.  Consequently, we create two modules for each port, one for packets coming out of the port and into BESS and one for packets leaving BESS and coming into the port.

    localhost:10514 $ add module PortOut npo {"port":"np"}
    localhost:10514 $ add module PortInc npi {"port":"np"}  
    localhost:10514 $ add module PortOut cpo {"port":"cp"}
    localhost:10514 $ add module PortInc cpi {"port":"cp"}

![](https://github.com/NetSys/bess/blob/develop/docs/images/controlling_BESS/C.PNG)

Verify the modules have been created:

    localhost:10514 $ show module
      npo::PortInc (np/VPort)
        Output gates:
      npi::PortOut (np/VPort)
        Output gates:
      cpo::PortOut (cp/VPort)
        Output gates:
      cpi::PortInc (cp/VPort)
        Output gates:

Finally, hook up each namespace's PortInc module to the other namespace's PortOut module

    localhost:10514 $ add connection npi cpo
    localhost:10514 $ add connection cpi npo
    
![](https://github.com/NetSys/bess/blob/develop/docs/images/controlling_BESS/D.PNG)

Verify the connections have been created in BESS

    localhost:10514 $ show pipeline
    +-----------+        +-----------+
    |    cpi    |        |    npo    |
    |  PortInc  |  0:0   |  PortOut  |
    |  cp/VPort | -----> |  np/VPort |
    +-----------+        +-----------+
    +-----------+        +-----------+
    |    npi    |        |    cpo    |
    |  PortInc  |  0:0   |  PortOut  |
    |  np/VPort | -----> |  cp/VPort |
    +-----------+        +-----------+
  
Observe the `0:0` above each connection.  The first number is the "ogate" from the [module](https://github.com/NetSys/bess/blob/develop/docs/module_details.md), here zero.  The second number is the number of packets that have travelled across this connection.  Looking at the modules again, we see that ogates have appeared on both `npi` and `cpi` (as packets leave each to the next module---`cpo` and `npo`, respectively---in their pipelines), while neither `npo` nor `cpo` posses ogates (as both are the last module in their respective pipelines)

    localhost:10514 $ show module
      npo::PortInc (np/VPort)
        Output gates:
      npi::PortOut (np/VPort)
       Output gates:
              0: batches 0                packets 0                -> cpo
      cpo::PortOut (cp/VPort)
        Output gates:
      cpi::PortInc (cp/VPort)
        Output gates:
              0: batches 0                packets 0                -> npo

Send several ping packets from `N` to `C`

    root@server:~# ping -c 3 192.168.10.2
    PING 192.168.10.2 (192.168.10.2) 56(84) bytes of data.
    64 bytes from 192.168.10.2: icmp_seq=1 ttl=64 time=0.138 ms
    64 bytes from 192.168.10.2: icmp_seq=2 ttl=64 time=0.056 ms
    64 bytes from 192.168.10.2: icmp_seq=3 ttl=64 time=0.056 ms

    --- 192.168.10.2 ping statistics ---
    3 packets transmitted, 3 received, 0% packet loss, time 1998ms
    rtt min/avg/max/mdev = 0.056/0.083/0.138/0.039 ms

which verifies connectivity and then examine the pipeline again, noting the traffic that has now passed across (five packets between ARP and ICMP)

    localhost:10514 $ show pipeline
    +-----------+        +-----------+
    |    cpi    |        |    npo    |
    |  PortInc  |  0:5   |  PortOut  |
    |  cp/VPort | -----> |  np/VPort |
    +-----------+        +-----------+
    +-----------+        +-----------+
    |    npi    |        |    cpo    |
    |  PortInc  |  0:5   |  PortOut  |
    |  np/VPort | -----> |  cp/VPort |
    +-----------+        +-----------+
  

We can also inspect packet contents in the CLI, which provides its own `tcpdump` command.

    localhost:10514 $ tcpdump cpi 0
      Running: tcpdump -r /tmp/tmpQsq36c
    reading from file /tmp/tmpQsq36c, link-type EN10MB (Ethernet)

Note that where the interface would normally go, we substitute the name of the module and ogate.
We will compare this output against `tcpdump`, run inside our second container

    root@6a3369457960:/# tcpdump -i eth0
    tcpdump: verbose output suppressed, use -v or -vv for full protocol decode
    listening on eth0, link-type EN10MB (Ethernet), capture size 65535 bytes

We now send packets from `nmap` from `N` to `C`

    root@server:~# nmap -p 25001 192.168.10.2

    Starting Nmap 6.47 ( http://nmap.org ) at 2016-03-16 18:43 PDT
    Nmap scan report for 192.168.10.2
    Host is up (0.000063s latency).
    PORT      STATE  SERVICE
    25001/tcp closed icl-twobase2
    MAC Address: 02:00:00:00:00:03 (Unknown)

    Nmap done: 1 IP address (1 host up) scanned in 13.53 seconds

and compare the output of `tcpdump` on `bessctl`

    18:43:28.151610 ARP, Request who-has 192.168.10.2 (Broadcast) tell 192.168.10.1, length 28
    18:43:41.383528 IP 192.168.10.1.39702 > 192.168.10.2.25001: Flags [S], seq 4020553680, win 1024, options [mss 1460], length 0
    18:43:41.483638 IP 192.168.10.1.39703 > 192.168.10.2.25001: Flags [S], seq 4020619217, win 1024, options [mss 1460], length 0
    18:43:46.387135 ARP, Reply 192.168.10.1 is-at 02:00:00:00:00:02 (oui Unknown), length 28

against that of `N`

    root@6a3369457960:/# tcpdump -i eth0
    tcpdump: verbose output suppressed, use -v or -vv for full protocol decode
    listening on eth0, link-type EN10MB (Ethernet), capture size 65535 bytes
    01:43:28.151627 ARP, Request who-has 192.168.10.2 (Broadcast) tell 192.168.10.1, length 28
    01:43:28.151635 ARP, Reply 192.168.10.2 is-at 02:00:00:00:00:03 (oui Unknown), length 28
    01:43:41.383539 IP 192.168.10.1.39702 > 192.168.10.2.25001: Flags [S], seq 4020553680, win 1024, options [mss 1460], length 0
    01:43:41.383565 IP 192.168.10.2.25001 > 192.168.10.1.39702: Flags [R.], seq 0, ack 4020553681, win 0, length 0
    01:43:41.483726 IP 192.168.10.1.39703 > 192.168.10.2.25001: Flags [S], seq 4020619217, win 1024, options [mss 1460], length 0
    01:43:41.483747 IP 192.168.10.2.25001 > 192.168.10.1.39703: Flags [R.], seq 0, ack 4020619218, win 0, length 0
    01:43:46.387080 ARP, Request who-has 192.168.10.1 tell 192.168.10.2, length 28
    01:43:46.387145 ARP, Reply 192.168.10.1 is-at 02:00:00:00:00:02 (oui Unknown), length 28

![](https://github.com/NetSys/bess/blob/develop/docs/images/controlling_BESS/E.PNG)

Noting that several of the packets seen in the latter are missing from the former.  The difference stems from the point of measurement.  In `bessctrl` we are observing just those packets leaving `C` on `eth0`, while in `N` we are seeing packets in both directions on its `eth0`.

---

## Inserting a firewall in our chain/pipeline

Next we will add a VNF packaged as a virtual machine.  To begin we will remove the connections between `C` and `N`

    localhost:10514 $ delete connection cpi ogate 0
    localhost:10514 $ delete connection npi ogate 0

![](https://github.com/NetSys/bess/blob/develop/docs/images/controlling_BESS/C.PNG)

and we can verify the disconnection

    localhost:10514 $ show pipeline
    +----------+
    |   cpi    |
    | PortInc  |
    | cp/VPort |
    +----------+
    +----------+
    |   cpo    |
    | PortOut  |
    | cp/VPort |
    +----------+
    +----------+
    |   npi    |
    | PortInc  |
    | np/VPort |
    +----------+
    +----------+
    |   npo    |
    | PortOut  |
    | np/VPort |
    +----------+

For good measure, let's try a ping from `N` to `C` just to convince ourselves

    root@c1:~# ping -c 3 192.168.10.2
    PING 192.168.10.2 (192.168.10.2) 56(84) bytes of data.

    --- 192.168.10.2 ping statistics ---
    3 packets transmitted, 0 received, 100% packet loss, time 2008ms


Now, let's add a VM into our pipeline, by first adding two `vhost_user` ports

    localhost:10514 $ add port vhost_user vpn
    localhost:10514 $ add port vhost_user vpc

![](https://github.com/NetSys/bess/blob/develop/docs/images/controlling_BESS/G.PNG)

and verify that the associated character devices to which we will hook up our VM have been created

    $ ls /tmp/sn_vhost_*
    /tmp/sn_vhost_vpc  /tmp/sn_vhost_vpn

then we can spin up `V` (the image used here is [VyOS](http://vyos.net/)) that is configured as a firewall which blocks traffic on port 25001

    $ sudo qemu-system-x86_64 -enable-kvm -cpu host -m 1024M \
           -smp 2,threads=1,sockets=1 \
           -chardev socket,id=char0,path=/tmp/sn_vhost_vpn \
           -netdev type=vhost-user,id=mynet0,chardev=char0,vhostforce \
           -device virtio-net-pci,netdev=mynet0,mac=52:54:00:02:d9:00 \
           -chardev socket,id=char1,path=/tmp/sn_vhost_vpc \
           -netdev type=vhost-user,id=mynet1,chardev=char1,vhostforce \
           -device virtio-net-pci,netdev=mynet1,mac=52:54:00:02:d9:01 \
           -object memory-backend-file,id=mem,size=1024M,mem-path=/mnt/huge,share=on \
           -numa node,memdev=mem -mem-prealloc -net user,hostfwd=tcp::10022-:22 \
           -net nic -nographic vm/vyos_fw.img
    Warning: path not on HugeTLBFS: /mnt/huge
    qemu-system-x86_64: -netdev type=vhost-user,id=mynet0,chardev=char0,vhostforce: chardev "char0" went up
    qemu-system-x86_64: -netdev type=vhost-user,id=mynet1,chardev=char1,vhostforce: chardev "char1" went up
    Press ESC to enter the Grub menu...

![](https://github.com/NetSys/bess/blob/develop/docs/images/controlling_BESS/H.PNG)

To each port, we attach `PortInc` and `PortOut` modules

    localhost:10514 $ add module PortOut vpno {"port":"vpn"}
    localhost:10514 $ add module PortInc vpni {"port":"vpn"}
    localhost:10514 $ add module PortOut vpco {"port":"vpc"}
    localhost:10514 $ add module PortInc vpci {"port":"vpc"}

![](https://github.com/NetSys/bess/blob/develop/docs/images/controlling_BESS/I.PNG)

and rewire the connections

    localhost:10514 $ add connection npi vpno
    localhost:10514 $ add connection vpci cpo
    localhost:10514 $ add connection cpi vpco
    localhost:10514 $ add connection vpni npo

![](https://github.com/NetSys/bess/blob/develop/docs/images/controlling_BESS/J.PNG)

Attempt to ping from `C` to `N` once again

    root@c1:~# ping -c 3 192.168.10.2
    PING 192.168.10.2 (192.168.10.2) 56(84) bytes of data.
    64 bytes from 192.168.10.2: icmp_seq=1 ttl=64 time=1.11 ms
    64 bytes from 192.168.10.2: icmp_seq=2 ttl=64 time=0.368 ms
    64 bytes from 192.168.10.2: icmp_seq=3 ttl=64 time=0.201 ms

    --- 192.168.10.2 ping statistics ---
    3 packets transmitted, 3 received, 0% packet loss, time 2000ms
    rtt min/avg/max/mdev = 0.201/0.561/1.114/0.396 ms

Now we will try `nmap` again (first setting up `tcpdump` on `C`), but recall that `V` blocks traffic on the port we were using

    root@c1:~# nmap -p 25001 192.168.10.2

    Starting Nmap 6.47 ( http://nmap.org ) at 2016-03-16 22:29 PDT
    Nmap scan report for 192.168.10.2
    Host is up (0.00060s latency).
    PORT      STATE    SERVICE
    25001/tcp filtered icl-twobase2
    MAC Address: 02:00:00:00:00:03 (Unknown)

    Nmap done: 1 IP address (1 host up) scanned in 13.54 seconds

and note that `nmap` now reports 25001 as being `filtered` instead of `closed`.  We can also verify that the packets were blocked by examining `C`'s output

    root@6e345089d2e2:/# tcpdump -i eth0
    tcpdump: verbose output suppressed, use -v or -vv for full protocol decode
    listening on eth0, link-type EN10MB (Ethernet), capture size 65535 bytes
    05:29:21.627983 ARP, Request who-has 192.168.10.2 (Broadcast) tell 192.168.10.1, length 28
    05:29:21.627992 ARP, Reply 192.168.10.2 is-at 02:00:00:00:00:03 (oui Unknown), length 28

(alternately, we could have run `tcpdump vpni 0` in `bessctl`)

---

## Scripting

`bessctl` can run a script in an extended python syntax that can call both `libbess-python`, along with modules defined in BESS's c-language core code.  Instead of using `bessctl` in console mode, we will use its command line options to start our packet generator on server `c1`, show the pipeline and then monitor the generator's output.

    user@c1$ bessctl run file ~/tutorial_scripts/pktgen.bess NUM_OVID=4,NUM_IVID=64,LIMIT_BPS=5000000000 -- show pipeline -- monitor port
    WARNING: No route found for IPv6 destination :: (no default route?)
    Environment variable "PKT_SIZE" is not set. Using default value "60"
    Environment variable "NUM_FLOWS" is not set. Using default value "100"
    +-----------+            +----------+
    | port_inc0 |            |  sink0   |
    |  PortInc  |  0:0       |   Sink   |
    | pmd0/PMD  | ---------> |    -     |
    +-----------+            +----------+
    +-----------+            +----------+            +--------------+           +-----------+
    |  source0  |            | rewrite0 |            |   rupdate0   |           | port_out0 |
    |  Source   |  0:11648   | Rewrite  |  0:10080   | RandomUpdate |  0:9184   |  PortOut  |
    |     -     | ---------> |    -     | ---------> |      -       | --------> | pmd0/PMD  |
    +-----------+            +----------+            +--------------+           +-----------+
    +-----------+            +----------+            +--------------+           +-----------+
    |  source1  |            | rewrite1 |            |   rupdate1   |           | port_out1 |
    |  Source   |  0:12064   | Rewrite  |  0:10208   | RandomUpdate |  0:9408   |  PortOut  |
    |     -     | ---------> |    -     | ---------> |      -       | --------> | pmd1/PMD  |
    +-----------+            +----------+            +--------------+           +-----------+
    +-----------+            +----------+
    | port_inc1 |            |  sink1   |
    |  PortInc  |  0:0       |   Sink   |
    | pmd1/PMD  | ---------> |    -     |
    +-----------+            +----------+
    Monitoring ports: pmd0, pmd1

    11:15:36.716742       INC     Mbps      Mpps   dropped          OUT     Mbps      Mpps   dropped
    ------------------------------------------------------------------------------------------------
    pmd0/PMD                       0.0     0.000         0                2499.5     3.720         0
    pmd1/PMD                       0.0     0.000         0                2062.6     3.069    652448
    ------------------------------------------------------------------------------------------------
    Total                          0.0     0.000         0                4562.0     6.789    652448

    11:15:37.718434       INC     Mbps      Mpps   dropped          OUT     Mbps      Mpps   dropped
    ------------------------------------------------------------------------------------------------
    pmd0/PMD                       0.0     0.000         0                2498.1     3.717         0
    pmd1/PMD                       0.0     0.000         0                2498.2     3.718         0
    ------------------------------------------------------------------------------------------------
    Total                          0.0     0.000         0                4996.3     7.435         0

Let's look at the core code for our packet generator

    # create port and PortInc/PortOut/Source module instances
    p = Port(driver='PMD', pci=pci_addr, size_inc_q=2048, size_out_q=2048)
    port_out = PortOut(port=p)
    port_inc = PortInc(port=p)
    src = Source()

    # add traffic classes to this cpu, attach to the module instances
    bess.add_worker(cpu, cpu)
    bess.add_tc('throttled%d' % cpu, wid=cpu, limit_bps=bps_per_nic);
    bess.add_tc('open%d' % cpu, wid=cpu)
    bess.attach_task(src.name, 0, tc='throttled%d' % cpu)
    bess.attach_task(port_inc.name, 0, tc='open%d' % cpu)

    # setup connections and module instances that don't need to be referenced elsewhere
    src -> Rewrite(templates=[pkt_bytes]) \
    -> RandomUpdate(vars=[{'offset': 14, 'size': 2, 'min': start_ovid, 'max': end_ovid}, \
                          {'offset': 18, 'size': 2, 'min': start_ivid, 'max': end_ivid}, \
                          {'offset': 42, 'size': 2, 'min': 2000, 'max': 2000 + NUM_FLOWS - 1}]) \
    -> port_out
    port_inc -> Sink()

Several [example](https://github.com/NetSys/bess/tree/develop/bessctl/conf/samples) BESS scripts come packaged with the source code 

---

## API

* Python [libbess-python](https://github.com/NetSys/bess/tree/develop/libbess-python), 
* [bessctl](https://github.com/NetSys/bess/tree/develop/bessctl) serves as an example
* Build whatever you'd like on top---OpenFlow interface is in progress.
