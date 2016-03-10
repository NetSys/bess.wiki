BESS provides several mechanisms to control its internal behavior
* CLI
* Scripting
* API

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

Follow the [instructions](https://github.com/NetSys/bess/wiki/Hook-up-a-network-namespace-to-BESS) to launch two network namespaces

![](https://github.com/NetSys/bess/blob/develop/docs/images/controlling_BESS/A.PNG)

 and create BESS ports for each (named `vp1` and `vp2` respectively).  

![](https://github.com/NetSys/bess/blob/develop/docs/images/controlling_BESS/B.PNG)


Then type `show port` to see both ports.

    localhost:10514 $ show port
      vp1/VPort
        Incoming (external -> BESS):
          packets: 0
          dropped: 0
          bytes  : 0
        Outgoing (BESS -> external):
          packets: 0
          dropped: 0
          bytes  : 0
      vp2/VPort
        Incoming (external -> BESS):
          packets: 0
          dropped: 0
          bytes  : 0
        Outgoing (BESS -> external):
          packets: 0
          dropped: 0
          bytes  : 0

As discussed in REFERENCE NEEDED HERE, BESS will process each packet according to a pipeline specified as a directed graph connecting modules, where each module defines one logical processing step.  Consequently, we create two modules for each port, one for packets coming out of the port and into BESS and one for packets leaving BESS and coming into the port.

    localhost:10514 $ add module PortOut vp1_out {"port":"vp1"}
    localhost:10514 $ add module PortInc vp1_inc {"port":"vp1"}
    
    localhost:10514 $ add module PortOut vp2_out {"port":"vp2"}
    localhost:10514 $ add module PortInc vp2_inc {"port":"vp2"}

![](https://github.com/NetSys/bess/blob/develop/docs/images/controlling_BESS/C.PNG)

Verify the modules have been created:

    localhost:10514 $ show module
      vp1_inc::PortInc (vp1/VPort)
        Output gates:
      vp1_out::PortOut (vp1/VPort)
        Output gates:
      vp2_out::PortOut (vp2/VPort)
        Output gates:
      vp2_inc::PortInc (vp2/VPort)
        Output gates:

Finally, hook up each namespace's PortInc module to the other namespace's PortOut module

    localhost:10514 $ add connection vp1_inc vp2_out
    localhost:10514 $ add connection vp2_inc vp1_out
    
![](https://github.com/NetSys/bess/blob/develop/docs/images/controlling_BESS/D.PNG)

Verify the connections have been created in BESS

    localhost:10514 $ show pipeline
    +-----------+        +-----------+
    |  vp1_inc  |        |  vp2_out  |
    |  PortInc  |  0:0   |  PortOut  |
    | vp1/VPort | -----> | vp2/VPort |
    +-----------+        +-----------+
    +-----------+        +-----------+
    |  vp2_inc  |        |  vp1_out  |
    |  PortInc  |  0:0   |  PortOut  |
    | vp2/VPort | -----> | vp1/VPort |
    +-----------+        +-----------+

Observe the `0:0` above each connection.  The first number is the "ogate" from the module, here zero.  The second number is the number of packets that have travelled across this connection.  Looking at the modules again, we see that ogates have appeared on both `vp1_inc` and `vp2_inc` (as packets leave each to the next module---`vp2_out` and `vp1_out`, respectively---in their pipelines), while neither `vp2_out` nor `vp1_out` posses ogates (as both are the last module in their respective pipelines)

    localhost:10514 $ show module
      vp1_inc::PortInc (vp1/VPort)
        Output gates:
              0: batches 0                packets 0                -> vp2_out
      vp1_out::PortOut (vp1/VPort)
        Output gates:
      vp2_out::PortOut (vp2/VPort)
        Output gates:
      vp2_inc::PortInc (vp2/VPort)
        Output gates:
              0: batches 0                packets 0                -> vp1_out

Send several ping packets from one namespace to the other, e.g., in namespace1

    root@c1:~# ping -c 3 192.168.10.2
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
    |  vp1_inc  |        |  vp2_out  |
    |  PortInc  |  0:5   |  PortOut  |
    | vp1/VPort | -----> | vp2/VPort |
    +-----------+        +-----------+
    +-----------+        +-----------+
    |  vp2_inc  |        |  vp1_out  |
    |  PortInc  |  0:5   |  PortOut  |
    | vp2/VPort | -----> | vp1/VPort |
    +-----------+        +-----------+
