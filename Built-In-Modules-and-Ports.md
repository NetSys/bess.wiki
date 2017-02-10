# Built-In Modules and Ports
<a name="top"/>

The module_msg.proto file is stored in `bess/protobuf/` and it supplies the glue between
bessd modules and bessctl modules. Whenever you call a function in bessctl, a corresponding function
is called on modules in bessd. This file lists all modules, their initialization parameters
and any functions that may be called on them. The communication between bessctl and bessd is handled by [grpc](http://www.grpc.io/) and [protobuf](https://developers.google.com/protocol-buffers/). 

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


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| rules | [ACL().Rule](#bess.pb.ACL().Rule) | repeated |  |


<a name="bess.pb.ACL().Rule"/>
### ACL().Rule


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| src_ip | [string](#string) | optional |  |
| dst_ip | [string](#string) | optional |  |
| src_port | [uint32](#uint32) | optional |  |
| dst_port | [uint32](#uint32) | optional |  |
| established | [bool](#bool) | optional |  |
| drop | [bool](#bool) | optional |  |


<a name="bess.pb.BPF()"/>
### BPF()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| filters | [BPF().Filter](#bess.pb.BPF().Filter) | repeated |  |


<a name="bess.pb.BPF().Filter"/>
### BPF().Filter


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| priority | [int64](#int64) | optional |  |
| filter | [string](#string) | optional |  |
| gate | [int64](#int64) | optional |  |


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


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.Bypass()"/>
### Bypass()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.Dump()"/>
### Dump()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| interval | [double](#double) | optional |  |


<a name="bess.pb.EtherEncap()"/>
### EtherEncap()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.ExactMatch()"/>
### ExactMatch()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| fields | [ExactMatch().Field](#bess.pb.ExactMatch().Field) | repeated |  |


<a name="bess.pb.ExactMatch().Field"/>
### ExactMatch().Field


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| size | [uint64](#uint64) | optional |  |
| mask | [uint64](#uint64) | optional |  |
| name | [string](#string) | optional |  |
| offset | [int64](#int64) | optional |  |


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


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| entries | [L2Forward.Add().Entry](#bess.pb.L2Forward.Add().Entry) | repeated |  |


<a name="bess.pb.L2Forward.Add().Entry"/>
### L2Forward.Add().Entry


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| addr | [string](#string) | optional |  |
| gate | [int64](#int64) | optional |  |


<a name="bess.pb.L2Forward.Delete()"/>
### L2Forward.Delete()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| addrs | [string](#string) | repeated |  |


<a name="bess.pb.L2Forward.Lookup()"/>
### L2Forward.Lookup()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| addrs | [string](#string) | repeated |  |


<a name="bess.pb.L2Forward.LookupResponse"/>
### L2Forward.LookupResponse


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| gates | [uint64](#uint64) | repeated |  |


<a name="bess.pb.L2Forward.Populate()"/>
### L2Forward.Populate()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| base | [string](#string) | optional |  |
| count | [int64](#int64) | optional |  |
| gate_count | [int64](#int64) | optional |  |


<a name="bess.pb.L2Forward.SetDefaultGate()"/>
### L2Forward.SetDefaultGate()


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


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.Measure.GetSummaryResponse"/>
### Measure.GetSummaryResponse


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| timestamp | [double](#double) | optional |  |
| packets | [uint64](#uint64) | optional |  |
| bits | [uint64](#uint64) | optional |  |
| total_latency_ns | [uint64](#uint64) | optional |  |
| latency_min_ns | [uint64](#uint64) | optional |  |
| latency_avg_ns | [uint64](#uint64) | optional |  |
| latency_max_ns | [uint64](#uint64) | optional |  |
| latency_50_ns | [uint64](#uint64) | optional |  |
| latency_99_ns | [uint64](#uint64) | optional |  |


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


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| burst | [int64](#int64) | optional |  |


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


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| burst | [int64](#int64) | optional |  |


<a name="bess.pb.Queue.SetSize()"/>
### Queue.SetSize()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| size | [uint64](#uint64) | optional |  |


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


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| burst | [int64](#int64) | optional |  |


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


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.Rewrite()"/>
### Rewrite()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| templates | [bytes](#bytes) | repeated |  |


<a name="bess.pb.Rewrite.Clear()"/>
### Rewrite.Clear()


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


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| gate | [uint64](#uint64) | optional |  |
| priority | [int64](#int64) | optional |  |
| values | [uint64](#uint64) | repeated |  |
| masks | [uint64](#uint64) | repeated |  |


<a name="bess.pb.WildcardMatch.Clear()"/>
### WildcardMatch.Clear()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.WildcardMatch.Delete()"/>
### WildcardMatch.Delete()


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| values | [uint64](#uint64) | repeated |  |
| masks | [uint64](#uint64) | repeated |  |


<a name="bess.pb.WildcardMatch.SetDefaultGate()"/>
### WildcardMatch.SetDefaultGate()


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
