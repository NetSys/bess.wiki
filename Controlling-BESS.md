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
* `show` --- output cumulative information related to various entities, e.g., `pipeline`, `port`, `module`
* `monitor` --- output current information, repeated at a one second interval, related to various entites
* `tcpdump` --- inspect packetized traffic passing through a given module's output gate (`ogate`)




    add port VPort NS container_pid=38405,name='test_namespace_eth0',ifname='eth0',ip_addr='192.168.10.1/24',mac_addr='02:00:00:00:00:02'
