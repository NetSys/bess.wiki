# Protocol Documentation
<a name="top"/>

## Table of Contents
* [module_msg.proto](#module_msg.proto)
 * [ACL()](#bess.pb.ACL())
 * [ACL().Rule](#bess.pb.ACL().Rule)
 * [BPF()](#bess.pb.BPF())
 * [BPF().Filter](#bess.pb.BPF().Filter)
 * [BPF.Clear()](#bess.pb.BPF.Clear())
 * [Buffer()](#bess.pb.Buffer())
 * [Bypass()](#bess.pb.Bypass())
 * [Dump()](#bess.pb.Dump())
 * [EtherEncap()](#bess.pb.EtherEncap())
 * [ExactMatch()](#bess.pb.ExactMatch())
 * [ExactMatch().Field](#bess.pb.ExactMatch().Field)
 * [ExactMatch.Add()](#bess.pb.ExactMatch.Add())
 * [ExactMatch.Clear()](#bess.pb.ExactMatch.Clear())
 * [ExactMatch.Delete()](#bess.pb.ExactMatch.Delete())
 * [ExactMatch.SetDefaultGate()](#bess.pb.ExactMatch.SetDefaultGate())
 * [FlowGen()](#bess.pb.FlowGen())
 * [GenericDecap()](#bess.pb.GenericDecap())
 * [GenericEncap()](#bess.pb.GenericEncap())
 * [GenericEncap().Field](#bess.pb.GenericEncap().Field)
 * [HashLB()](#bess.pb.HashLB())
 * [HashLB.SetGates()](#bess.pb.HashLB.SetGates())
 * [HashLB.SetMode()](#bess.pb.HashLB.SetMode())
 * [IPEncap()](#bess.pb.IPEncap())
 * [IPLookup()](#bess.pb.IPLookup())
 * [IPLookup.Add()](#bess.pb.IPLookup.Add())
 * [IPLookup.Clear()](#bess.pb.IPLookup.Clear())
 * [L2Forward()](#bess.pb.L2Forward())
 * [L2Forward.Add()](#bess.pb.L2Forward.Add())
 * [L2Forward.Add().Entry](#bess.pb.L2Forward.Add().Entry)
 * [L2Forward.Delete()](#bess.pb.L2Forward.Delete())
 * [L2Forward.Lookup()](#bess.pb.L2Forward.Lookup())
 * [L2Forward.LookupResponse](#bess.pb.L2Forward.LookupResponse)
 * [L2Forward.Populate()](#bess.pb.L2Forward.Populate())
 * [L2Forward.SetDefaultGate()](#bess.pb.L2Forward.SetDefaultGate())
 * [MACSwap()](#bess.pb.MACSwap())
 * [Measure()](#bess.pb.Measure())
 * [Measure.GetSummary()](#bess.pb.Measure.GetSummary())
 * [Measure.GetSummaryResponse](#bess.pb.Measure.GetSummaryResponse)
 * [Merge()](#bess.pb.Merge())
 * [MetadataTest()](#bess.pb.MetadataTest())
 * [MetadataTest().ReadEntry](#bess.pb.MetadataTest().ReadEntry)
 * [MetadataTest().UpdateEntry](#bess.pb.MetadataTest().UpdateEntry)
 * [MetadataTest().WriteEntry](#bess.pb.MetadataTest().WriteEntry)
 * [NAT()](#bess.pb.NAT())
 * [NAT().Rule](#bess.pb.NAT().Rule)
 * [NoOp()](#bess.pb.NoOp())
 * [PortInc()](#bess.pb.PortInc())
 * [PortInc.SetBurst()](#bess.pb.PortInc.SetBurst())
 * [PortOut()](#bess.pb.PortOut())
 * [Queue()](#bess.pb.Queue())
 * [Queue.SetBurst()](#bess.pb.Queue.SetBurst())
 * [Queue.SetSize()](#bess.pb.Queue.SetSize())
 * [QueueInc()](#bess.pb.QueueInc())
 * [QueueInc.SetBurst()](#bess.pb.QueueInc.SetBurst())
 * [QueueOut()](#bess.pb.QueueOut())
 * [RandomUpdate()](#bess.pb.RandomUpdate())
 * [RandomUpdate().Field](#bess.pb.RandomUpdate().Field)
 * [RandomUpdate.Clear()](#bess.pb.RandomUpdate.Clear())
 * [Rewrite()](#bess.pb.Rewrite())
 * [Rewrite.Clear()](#bess.pb.Rewrite.Clear())
 * [RoundRobin()](#bess.pb.RoundRobin())
 * [RoundRobin.SetGates()](#bess.pb.RoundRobin.SetGates())
 * [RoundRobin.SetMode()](#bess.pb.RoundRobin.SetMode())
 * [SetMetadata()](#bess.pb.SetMetadata())
 * [SetMetadata().Attribute](#bess.pb.SetMetadata().Attribute)
 * [Sink()](#bess.pb.Sink())
 * [Source()](#bess.pb.Source())
 * [Source.SetBurst()](#bess.pb.Source.SetBurst())
 * [Source.SetPktSize()](#bess.pb.Source.SetPktSize())
 * [Split()](#bess.pb.Split())
 * [Timestamp()](#bess.pb.Timestamp())
 * [Update()](#bess.pb.Update())
 * [Update().Field](#bess.pb.Update().Field)
 * [Update.Clear()](#bess.pb.Update.Clear())
 * [UrlFilter()](#bess.pb.UrlFilter())
 * [UrlFilter().Url](#bess.pb.UrlFilter().Url)
 * [VLANPop()](#bess.pb.VLANPop())
 * [VLANPush()](#bess.pb.VLANPush())
 * [VLANSplit()](#bess.pb.VLANSplit())
 * [VXLANDecap()](#bess.pb.VXLANDecap())
 * [VXLANEncap()](#bess.pb.VXLANEncap())
 * [WildcardMatch()](#bess.pb.WildcardMatch())
 * [WildcardMatch().Field](#bess.pb.WildcardMatch().Field)
 * [WildcardMatch.Add()](#bess.pb.WildcardMatch.Add())
 * [WildcardMatch.Clear()](#bess.pb.WildcardMatch.Clear())
 * [WildcardMatch.Delete()](#bess.pb.WildcardMatch.Delete())
 * [WildcardMatch.SetDefaultGate()](#bess.pb.WildcardMatch.SetDefaultGate())
* [Scalar Value Types](#scalar-value-types)

<a name="module_msg.proto"/>
<p align="right"><a href="#top">Top</a></p>

## module_msg.proto



<a name="bess.pb.ACL()"/>
### ACL()
The module ACL creates an access control module which by default blocks all traffic, unless it contains a rule which specifies otherwise.
Examples of ACL can be found in [acl.bess](https://github.com/NetSys/bess/blob/master/bessctl/conf/samples/acl.bess)

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| rules | [ACL().Rule](#bess.pb.ACL().Rule) | repeated | A list of ACL rules. |


<a name="bess.pb.ACL().Rule"/>
### ACL().Rule
One ACL rule is represented by the following 6-tuple.

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| src_ip | [string](#string) | optional | Source IP block in CIDR. Wildcard if "". |
| dst_ip | [string](#string) | optional | Destination IP block in CIDR. Wildcard if "". |
| src_port | [uint32](#uint32) | optional | Source port: 80. Wildcard if 0. |
| dst_port | [uint32](#uint32) | optional | Destination port. Wildcard if 0. |
| established | [bool](#bool) | optional | Not implemented |
| drop | [bool](#bool) | optional | Drop matched packets if true. |


<a name="bess.pb.BPF()"/>
### BPF()
The BPF module is an access control module that selects packets based on whether they match a BPF rule.

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| filters | [BPF().Filter](#bess.pb.BPF().Filter) | repeated | The BPF initialized function takes a list of BPF filters. |


<a name="bess.pb.BPF().Filter"/>
### BPF().Filter
One BPF filter is represented by the following 3-tuple.

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| priority | [int64](#int64) | optional | The prioirty level for this rule. If a packet matches multiple rules, it will be forwarded out the gate with the highest priority. |
| filter | [string](#string) | optional | The actual BPF string. |
| gate | [int64](#int64) | optional | What gate to forward packets that match this BPF to. |


<a name="bess.pb.BPF.Clear()"/>
### BPF.Clear()
The BPF module has a command `clear()` that takes no parameters.
Example in bessctl:
    filter::BPF("src port 80")
    filter.clear()
This command removes all filters from the module.

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.Buffer()"/>
### Buffer()
The Buffer module takes no parameters to initialize (ie, `Buffer()` is sufficient to create one).
Buffer accepts packets and stores them; it may forard them to the next module only after it has
received enough packets to fill an entire PacketBatch.

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.Bypass()"/>
### Bypass()
The Bypass module bypasses packets without any processing. It requires no parameters to initialize. Bypass is useful primarily for testing and performance evaluation.

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.Dump()"/>
### Dump()
The Dump module blindly forwards packets without modifying them. It periodically samples a packet and prints out out to the BESS log (by default stored in `/tmp/bessd.INFO`).

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| interval | [double](#double) | optional | How frequently to sample and print a packet, in seconds. |


<a name="bess.pb.EtherEncap()"/>
### EtherEncap()
The EtherEncap module wraps packets in an Ethernet header, but it takes no parameters. Instead, Ethernet source, destination, and type are pulled from a packet's metadata.
For example: `SetMetadata('dst_mac', 11:22:33:44:55) -> EtherEncap()`
This is useful when upstream modules wish to assign a MAC address to a packet, e.g., due to an ARP request.

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.ExactMatch()"/>
### ExactMatch()
The ExactMatch module splits packets along output gates according to exact match values in arbitrary packet fields.
As parameters, you must specify which fields in the packet to match over. You can add rules using the function `ExactMatch.add(...)`
Fields may be stored either in the packet data or the packet metadata.
An example script using the ExactMatch code is found
in [`bess/bessctl/conf/samples/exactmatch.bess`](https://github.com/NetSys/bess/blob/master/bessctl/conf/samples/exactmatch.bess).

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| fields | [ExactMatch().Field](#bess.pb.ExactMatch().Field) | repeated | A list of ExactMatch Fields |


<a name="bess.pb.ExactMatch().Field"/>
### ExactMatch().Field
An ExactMatch Field specifies a field over which to check for ExactMatch rules.

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| size | [uint64](#uint64) | optional | The length, in bytes, of the field to inspect. |
| mask | [uint64](#uint64) | optional | A bitmask over the field to specify which bits to inspect (default 0xff). |
| name | [string](#string) | optional | Metadata attribute name. |
| offset | [int64](#int64) | optional | The offset, in bytes, from the start of the packet that the field resides in. |


<a name="bess.pb.ExactMatch.Add()"/>
### ExactMatch.Add()
The ExactMatch module has a command `add(...)` that takes two parameters.
The ExactMatch initializer specifies what fields in a packet to inspect; add() specifies
which values to check for over these fields.
Add() inserts a new rule into the ExactMatch module such that traffic matching i
that bytestring will be forwarded
out a specified gate.
Example use: `add(fields=[aton('12.3.4.5'), aton('5.4.3.2')], gate=2)`

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| gate | [uint64](#uint64) | optional | The gate to forward out packets that mach this rule. |
| fields | [bytes](#bytes) | repeated | The exact match values to check for |


<a name="bess.pb.ExactMatch.Clear()"/>
### ExactMatch.Clear()
The ExactMatch module has a command `clear()` which takes no parameters.
This command removes all rules from the ExactMatch module.

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.ExactMatch.Delete()"/>
### ExactMatch.Delete()
The ExactMatch module has a command `delete(...)` which deletes an existing rule.
Example use: `delete(fields=[aton('12.3.4.5'), aton('5.4.3.2')])`

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| fields | [bytes](#bytes) | repeated | The field values for the rule to be deleted. |


<a name="bess.pb.ExactMatch.SetDefaultGate()"/>
### ExactMatch.SetDefaultGate()
The ExactMatch module has a command `setDefaultGate(...)` which takes one parameter.
This command routes all traffic which does _not_ match a rule to a specified gate.
Example use in bessctl: `setDefaultGate(gate=2)`

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| gate | [uint64](#uint64) | optional | The gate number to send the default traffic out. |


<a name="bess.pb.FlowGen()"/>
### FlowGen()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| template | [bytes](#bytes) | optional |  |
| pps | [double](#double) | optional |  |
| flow_rate | [double](#double) | optional |  |
| flow_duration | [double](#double) | optional |  |
| arrival | [string](#string) | optional |  |
| duration | [string](#string) | optional |  |
| quick_rampup | [bool](#bool) | optional |  |
| ip_src_range | [uint32](#uint32) | optional |  |
| ip_dst_range | [uint32](#uint32) | optional |  |
| port_src_range | [uint32](#uint32) | optional |  |
| port_dst_range | [uint32](#uint32) | optional |  |


<a name="bess.pb.GenericDecap()"/>
### GenericDecap()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| bytes | [uint64](#uint64) | optional |  |


<a name="bess.pb.GenericEncap()"/>
### GenericEncap()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| fields | [GenericEncap().Field](#bess.pb.GenericEncap().Field) | repeated |  |


<a name="bess.pb.GenericEncap().Field"/>
### GenericEncap().Field


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| size | [uint64](#uint64) | optional |  |
| attr_name | [string](#string) | optional |  |
| value | [uint64](#uint64) | optional |  |


<a name="bess.pb.HashLB()"/>
### HashLB()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| gates | [int64](#int64) | repeated |  |
| mode | [string](#string) | optional |  |


<a name="bess.pb.HashLB.SetGates()"/>
### HashLB.SetGates()
The HashLB module has a command `setGates(...)` which takes one parameter.
This function takes in a list of gate numbers to send hashed traffic out over.
Example use in bessctl: `lb.setGates(gates=[0,1,2,3])`

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| gates | [int64](#int64) | repeated | A list of gate numbers to load balance traffic over |


<a name="bess.pb.HashLB.SetMode()"/>
### HashLB.SetMode()
The HashLB module has a command `setMode(...)` which takes one parameter.
The mode specifies whether the load balancer will hash over the src/dest ethernet header (l2),
over the src/dest IP addresses (l3), or over the flow 5-tuple (l4).
Example use in bessctl: `lb.setMode('l2')`

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| mode | [string](#string) | optional | What fields to hash over, l1, l2, or l3 are only valid values. |


<a name="bess.pb.IPEncap()"/>
### IPEncap()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.IPLookup()"/>
### IPLookup()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.IPLookup.Add()"/>
### IPLookup.Add()
The IPLookup module has a command `add(...)` which takes three paramters.
This function accepts the routing rules -- CIDR prefix, CIDR prefix length, and what gate to forward
matching traffic out on.
Example use in bessctl: `table.add(prefix='10.0.0.0', prefix_len=8, gate=2)`

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| prefix | [string](#string) | optional | The CIDR IP part of the prefix to match |
| prefix_len | [uint64](#uint64) | optional | The prefix length |
| gate | [uint64](#uint64) | optional | The number of the gate to forward matching traffic on. |


<a name="bess.pb.IPLookup.Clear()"/>
### IPLookup.Clear()
The IPLookup module has a command `clear()` which takes no parameters.
This function removes all rules in the IPLookup table.
Example use in bessctl: `myiplookuptable.clear()`

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.L2Forward()"/>
### L2Forward()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| size | [int64](#int64) | optional |  |
| bucket | [int64](#int64) | optional |  |


<a name="bess.pb.L2Forward.Add()"/>
### L2Forward.Add()
The L2Forward module forwards traffic via exact match over the Ethernet
destination address. The command `add(...)`  allows you to specifiy a
MAC address and which gate the L2Forward module should direct it out of.

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| entries | [L2Forward.Add().Entry](#bess.pb.L2Forward.Add().Entry) | repeated |  |


<a name="bess.pb.L2Forward.Add().Entry"/>
### L2Forward.Add().Entry


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| addr | [string](#string) | optional | The MAC address to match |
| gate | [int64](#int64) | optional | Which gate to send out traffic matching this address. |


<a name="bess.pb.L2Forward.Delete()"/>
### L2Forward.Delete()
The L2Forward module has a function `delete(...)` to remove a rule
from the MAC forwarding table.

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| addrs | [string](#string) | repeated | The address to remove from the forwarding table |


<a name="bess.pb.L2Forward.Lookup()"/>
### L2Forward.Lookup()
The L2Forward module has a function `lookup(...)` to query what output gate
a given MAC address will be forwared to; it returns the gate ID number.

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| addrs | [string](#string) | repeated | The MAC address to query for |


<a name="bess.pb.L2Forward.LookupResponse"/>
### L2Forward.LookupResponse
This message type provides the reponse to the L2Forward function `lookup(..)`.
It returns the gate that a requested MAC address is currently assigned to.

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| gates | [uint64](#uint64) | repeated | The gate ID that the requested MAC address maps to |


<a name="bess.pb.L2Forward.Populate()"/>
### L2Forward.Populate()
The L2Forward module has a command `populate(...)` which allows for fast creation
of the forwarding table given a range of MAC addresses. The funciton takes in a
'base' MAC address, a count (number of MAC addresses), and a gate_id. The module
will route all MAC addresses starting from the base address, up to base+count address
round-robin over gate_count total gates.
For example, `populate(base='11:22:33:44:00', count = 10, gate_count = 2) would
route addresses 11:22:33:44::(00, 02, 04, 06, 08) out a gate 0 and the odd-suffixed
addresses out gate 1.

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| base | [string](#string) | optional | The base MAC address |
| count | [int64](#int64) | optional | How many addresses beyond base to populate into the routing table |
| gate_count | [int64](#int64) | optional | How many gates to create in the L2Forward module. |


<a name="bess.pb.L2Forward.SetDefaultGate()"/>
### L2Forward.SetDefaultGate()
For traffic reaching the L2Forward module which does not match a MAC rule,
the function `setDefaultGate(...)` allows you to specify a default gate
to direct unmatched traffic to.

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| gate | [int64](#int64) | optional |  |


<a name="bess.pb.MACSwap()"/>
### MACSwap()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.Measure()"/>
### Measure()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| warmup | [int64](#int64) | optional |  |


<a name="bess.pb.Measure.GetSummary()"/>
### Measure.GetSummary()
This function requests a summary of the statistics stored in the Measure module.
It takes no parameters and returns a GetSummaryResponse.

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.Measure.GetSummaryResponse"/>
### Measure.GetSummaryResponse
The Measure module function `getSummary()` takes no parameters and returns the following
values.

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| timestamp | [double](#double) | optional | What time it is now? |
| packets | [uint64](#uint64) | optional | The total number of packets seen by this module. |
| bits | [uint64](#uint64) | optional | The total number of bits seen by this module. |
| total_latency_ns | [uint64](#uint64) | optional | Sum of all round trip times across all packets |
| latency_min_ns | [uint64](#uint64) | optional | The minimum latency for any packet observed by the Measure module. |
| latency_avg_ns | [uint64](#uint64) | optional | The average latency for all packets. |
| latency_max_ns | [uint64](#uint64) | optional | The max latency for any packet |
| latency_50_ns | [uint64](#uint64) | optional | The 50th percentile latency over all packets |
| latency_99_ns | [uint64](#uint64) | optional | The 99th percentile latency over all packets. |


<a name="bess.pb.Merge()"/>
### Merge()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.MetadataTest()"/>
### MetadataTest()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| read | [MetadataTest().ReadEntry](#bess.pb.MetadataTest().ReadEntry) | repeated |  |
| write | [MetadataTest().WriteEntry](#bess.pb.MetadataTest().WriteEntry) | repeated |  |
| update | [MetadataTest().UpdateEntry](#bess.pb.MetadataTest().UpdateEntry) | repeated |  |


<a name="bess.pb.MetadataTest().ReadEntry"/>
### MetadataTest().ReadEntry


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) | optional |  |
| value | [int64](#int64) | optional |  |


<a name="bess.pb.MetadataTest().UpdateEntry"/>
### MetadataTest().UpdateEntry


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) | optional |  |
| value | [int64](#int64) | optional |  |


<a name="bess.pb.MetadataTest().WriteEntry"/>
### MetadataTest().WriteEntry


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) | optional |  |
| value | [int64](#int64) | optional |  |


<a name="bess.pb.NAT()"/>
### NAT()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| rules | [NAT().Rule](#bess.pb.NAT().Rule) | repeated |  |


<a name="bess.pb.NAT().Rule"/>
### NAT().Rule


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| internal_addr_block | [string](#string) | optional | Internal IP block in CIDR. |
| external_addr_block | [string](#string) | optional | External IP block in CIDR. |


<a name="bess.pb.NoOp()"/>
### NoOp()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.PortInc()"/>
### PortInc()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| port | [string](#string) | optional |  |
| burst | [int64](#int64) | optional |  |
| prefetch | [bool](#bool) | optional |  |


<a name="bess.pb.PortInc.SetBurst()"/>
### PortInc.SetBurst()
The module PortInc has a function SetBurst that allows you to specify the maximum number of packets to be stored in a single PacketBatch released by the module.

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| burst | [int64](#int64) | optional | The maximum "burst" of packets (ie, the maximum batch size) |


<a name="bess.pb.PortOut()"/>
### PortOut()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| port | [string](#string) | optional |  |


<a name="bess.pb.Queue()"/>
### Queue()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| size | [uint64](#uint64) | optional |  |
| burst | [int64](#int64) | optional |  |
| prefetch | [bool](#bool) | optional |  |


<a name="bess.pb.Queue.SetBurst()"/>
### Queue.SetBurst()
The module QueueInc has a function `setBurst(...)` that allows you to specify the maximum number of packets to be stored in a single PacketBatch released by the module.

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| burst | [int64](#int64) | optional | The maximum "burst" of packets (ie, the maximum batch size) |


<a name="bess.pb.Queue.SetSize()"/>
### Queue.SetSize()
The module QueueInc has a function `setSize(...)` that allows specifying the size of the queue in total number of packets.

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| size | [uint64](#uint64) | optional | The maximum number of packets to store in the queue. |


<a name="bess.pb.QueueInc()"/>
### QueueInc()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| port | [string](#string) | optional |  |
| qid | [uint64](#uint64) | optional |  |
| burst | [int64](#int64) | optional |  |
| prefetch | [bool](#bool) | optional |  |


<a name="bess.pb.QueueInc.SetBurst()"/>
### QueueInc.SetBurst()
The module QueueInc has a function `setBurst(...)` that allows you to specify the maximum number of packets to be stored in a single PacketBatch released by the module.

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| burst | [int64](#int64) | optional | The maximum "burst" of packets (ie, the maximum batch size) |


<a name="bess.pb.QueueOut()"/>
### QueueOut()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| port | [string](#string) | optional |  |
| qid | [uint64](#uint64) | optional |  |


<a name="bess.pb.RandomUpdate()"/>
### RandomUpdate()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| fields | [RandomUpdate().Field](#bess.pb.RandomUpdate().Field) | repeated |  |


<a name="bess.pb.RandomUpdate().Field"/>
### RandomUpdate().Field


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| offset | [int64](#int64) | optional |  |
| size | [uint64](#uint64) | optional |  |
| min | [uint64](#uint64) | optional |  |
| max | [uint64](#uint64) | optional |  |


<a name="bess.pb.RandomUpdate.Clear()"/>
### RandomUpdate.Clear()
The function `clear()` for RandomUpdate takes no parameters and clears all state in the module.

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.Rewrite()"/>
### Rewrite()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| templates | [bytes](#bytes) | repeated |  |


<a name="bess.pb.Rewrite.Clear()"/>
### Rewrite.Clear()
The function `clear()` for Rewrite takes no parameters and clears all state in the module.

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.RoundRobin()"/>
### RoundRobin()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| gates | [int64](#int64) | repeated |  |
| mode | [string](#string) | optional |  |


<a name="bess.pb.RoundRobin.SetGates()"/>
### RoundRobin.SetGates()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| gates | [int64](#int64) | repeated |  |


<a name="bess.pb.RoundRobin.SetMode()"/>
### RoundRobin.SetMode()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| mode | [string](#string) | optional |  |


<a name="bess.pb.SetMetadata()"/>
### SetMetadata()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| attrs | [SetMetadata().Attribute](#bess.pb.SetMetadata().Attribute) | repeated |  |


<a name="bess.pb.SetMetadata().Attribute"/>
### SetMetadata().Attribute


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) | optional |  |
| size | [uint64](#uint64) | optional |  |
| value_int | [uint64](#uint64) | optional |  |
| value_bin | [bytes](#bytes) | optional |  |
| offset | [int64](#int64) | optional |  |


<a name="bess.pb.Sink()"/>
### Sink()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.Source()"/>
### Source()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| pkt_size | [uint64](#uint64) | optional |  |
| burst | [uint64](#uint64) | optional |  |


<a name="bess.pb.Source.SetBurst()"/>
### Source.SetBurst()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| burst | [uint64](#uint64) | optional |  |


<a name="bess.pb.Source.SetPktSize()"/>
### Source.SetPktSize()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| pkt_size | [uint64](#uint64) | optional |  |


<a name="bess.pb.Split()"/>
### Split()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| size | [uint64](#uint64) | optional |  |
| name | [string](#string) | optional |  |
| offset | [int64](#int64) | optional |  |


<a name="bess.pb.Timestamp()"/>
### Timestamp()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.Update()"/>
### Update()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| fields | [Update().Field](#bess.pb.Update().Field) | repeated |  |


<a name="bess.pb.Update().Field"/>
### Update().Field


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| offset | [int64](#int64) | optional |  |
| size | [uint64](#uint64) | optional |  |
| value | [uint64](#uint64) | optional |  |


<a name="bess.pb.Update.Clear()"/>
### Update.Clear()
The function `clear()` for Update takes no parameters and clears all state in the module.

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.UrlFilter()"/>
### UrlFilter()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| blacklist | [UrlFilter().Url](#bess.pb.UrlFilter().Url) | repeated |  |


<a name="bess.pb.UrlFilter().Url"/>
### UrlFilter().Url


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| host | [string](#string) | optional | Host field, e.g. "www.google.com" |
| path | [string](#string) | optional | Path prefix, e.g. "/" |


<a name="bess.pb.VLANPop()"/>
### VLANPop()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.VLANPush()"/>
### VLANPush()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| tci | [uint64](#uint64) | optional |  |


<a name="bess.pb.VLANSplit()"/>
### VLANSplit()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.VXLANDecap()"/>
### VXLANDecap()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.VXLANEncap()"/>
### VXLANEncap()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| dstport | [uint64](#uint64) | optional |  |


<a name="bess.pb.WildcardMatch()"/>
### WildcardMatch()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| fields | [WildcardMatch().Field](#bess.pb.WildcardMatch().Field) | repeated |  |


<a name="bess.pb.WildcardMatch().Field"/>
### WildcardMatch().Field


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| size | [uint64](#uint64) | optional |  |
| offset | [uint64](#uint64) | optional |  |
| attribute | [string](#string) | optional |  |


<a name="bess.pb.WildcardMatch.Add()"/>
### WildcardMatch.Add()
The module WildcardMatch has a command `add(...)` which inserts a new rule into the WildcardMatch module. For an example of code using WilcardMatch see `bess/bessctl/conf/samples/wildcardmatch.bess`.

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| gate | [uint64](#uint64) | optional | The gate to direct traffic matching this rule to. |
| priority | [int64](#int64) | optional | If a packet matches multiple rules, the rule with higher priority will be applied. If priorities are equal behavior is undefined. |
| values | [uint64](#uint64) | repeated | The values to check for in each fieild. |
| masks | [uint64](#uint64) | repeated | The bitmask for each field -- set 0x0 to ignore the field altogether. |


<a name="bess.pb.WildcardMatch.Clear()"/>
### WildcardMatch.Clear()
The function `clear()` for WildcardMatch takes no parameters, it clears
all state in the WildcardMatch module (is equivalent to calling delete for all rules)

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.WildcardMatch.Delete()"/>
### WildcardMatch.Delete()
The module WildcardMatch has a command `delete(...)` which removes a rule -- simply specify the values and masks from the previously inserted rule to remove them.

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| values | [uint64](#uint64) | repeated | The values being checked for in the rule |
| masks | [uint64](#uint64) | repeated | The bitmask from the rule. |


<a name="bess.pb.WildcardMatch.SetDefaultGate()"/>
### WildcardMatch.SetDefaultGate()
For traffic which does not match any rule in the WildcardMatch module,
the `setDefaultGate(...)` function specifies which gate to send this extra traffic to.

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| gate | [uint64](#uint64) | optional |  |







<a name="scalar-value-types"/>
## Scalar Value Types

| .proto Type | Notes | C++ Type | Java Type | Python Type |
| ----------- | ----- | -------- | --------- | ----------- |
| <a name="double"/> double |  | double | double | float |
| <a name="float"/> float |  | float | float | float |
| <a name="int32"/> int32 | Uses variable-length encoding. Inefficient for encoding negative numbers – if your field is likely to have negative values, use sint32 instead. | int32 | int | int |
| <a name="int64"/> int64 | Uses variable-length encoding. Inefficient for encoding negative numbers – if your field is likely to have negative values, use sint64 instead. | int64 | long | int/long |
| <a name="uint32"/> uint32 | Uses variable-length encoding. | uint32 | int | int/long |
| <a name="uint64"/> uint64 | Uses variable-length encoding. | uint64 | long | int/long |
| <a name="sint32"/> sint32 | Uses variable-length encoding. Signed int value. These more efficiently encode negative numbers than regular int32s. | int32 | int | int |
| <a name="sint64"/> sint64 | Uses variable-length encoding. Signed int value. These more efficiently encode negative numbers than regular int64s. | int64 | long | int/long |
| <a name="fixed32"/> fixed32 | Always four bytes. More efficient than uint32 if values are often greater than 2^28. | uint32 | int | int |
| <a name="fixed64"/> fixed64 | Always eight bytes. More efficient than uint64 if values are often greater than 2^56. | uint64 | long | int/long |
| <a name="sfixed32"/> sfixed32 | Always four bytes. | int32 | int | int |
| <a name="sfixed64"/> sfixed64 | Always eight bytes. | int64 | long | int/long |
| <a name="bool"/> bool |  | bool | boolean | boolean |
| <a name="string"/> string | A string must always contain UTF-8 encoded or 7-bit ASCII text. | string | String | str/unicode |
| <a name="bytes"/> bytes | May contain any arbitrary sequence of bytes. | string | ByteString | str |
