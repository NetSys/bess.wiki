# Built-In Modules and Ports
<a name="top"/>

The module_msg.proto file is stored in `bess/protobuf/` and it supplies the glue between
bessd modules and bessctl modules. Whenever you call a function in bessctl, a corresponding function
is called on modules in bessd. This file lists all modules, their initialization parameters
and any functions that may be called on them. The communication between bessctl and bessd is handled by [grpc](http://www.grpc.io/) and [protobuf](https://developers.google.com/protocol-buffers/). 

## Table of Contents
* [module_msg.proto](#module_msg.proto)
 * [ACLArg](#bess.pb.ACLArg)
 * [ACLArg.Rule](#bess.pb.ACLArg.Rule)
 * [BPFArg](#bess.pb.BPFArg)
 * [BPFArg.Filter](#bess.pb.BPFArg.Filter)
 * [BPFCommandClearArg](#bess.pb.BPFCommandClearArg)
 * [BufferArg](#bess.pb.BufferArg)
 * [BypassArg](#bess.pb.BypassArg)
 * [DumpArg](#bess.pb.DumpArg)
 * [EtherEncapArg](#bess.pb.EtherEncapArg)
 * [ExactMatchArg](#bess.pb.ExactMatchArg)
 * [ExactMatchArg.Field](#bess.pb.ExactMatchArg.Field)
 * [ExactMatchCommandAddArg](#bess.pb.ExactMatchCommandAddArg)
 * [ExactMatchCommandClearArg](#bess.pb.ExactMatchCommandClearArg)
 * [ExactMatchCommandDeleteArg](#bess.pb.ExactMatchCommandDeleteArg)
 * [ExactMatchCommandSetDefaultGateArg](#bess.pb.ExactMatchCommandSetDefaultGateArg)
 * [FlowGenArg](#bess.pb.FlowGenArg)
 * [GenericDecapArg](#bess.pb.GenericDecapArg)
 * [GenericEncapArg](#bess.pb.GenericEncapArg)
 * [GenericEncapArg.Field](#bess.pb.GenericEncapArg.Field)
 * [HashLBArg](#bess.pb.HashLBArg)
 * [HashLBCommandSetGatesArg](#bess.pb.HashLBCommandSetGatesArg)
 * [HashLBCommandSetModeArg](#bess.pb.HashLBCommandSetModeArg)
 * [IPEncapArg](#bess.pb.IPEncapArg)
 * [IPLookupArg](#bess.pb.IPLookupArg)
 * [IPLookupCommandAddArg](#bess.pb.IPLookupCommandAddArg)
 * [IPLookupCommandClearArg](#bess.pb.IPLookupCommandClearArg)
 * [L2ForwardArg](#bess.pb.L2ForwardArg)
 * [L2ForwardCommandAddArg](#bess.pb.L2ForwardCommandAddArg)
 * [L2ForwardCommandAddArg.Entry](#bess.pb.L2ForwardCommandAddArg.Entry)
 * [L2ForwardCommandDeleteArg](#bess.pb.L2ForwardCommandDeleteArg)
 * [L2ForwardCommandLookupArg](#bess.pb.L2ForwardCommandLookupArg)
 * [L2ForwardCommandLookupResponse](#bess.pb.L2ForwardCommandLookupResponse)
 * [L2ForwardCommandPopulateArg](#bess.pb.L2ForwardCommandPopulateArg)
 * [L2ForwardCommandSetDefaultGateArg](#bess.pb.L2ForwardCommandSetDefaultGateArg)
 * [MACSwapArg](#bess.pb.MACSwapArg)
 * [MeasureArg](#bess.pb.MeasureArg)
 * [MeasureCommandGetSummaryArg](#bess.pb.MeasureCommandGetSummaryArg)
 * [MeasureCommandGetSummaryResponse](#bess.pb.MeasureCommandGetSummaryResponse)
 * [MergeArg](#bess.pb.MergeArg)
 * [MetadataTestArg](#bess.pb.MetadataTestArg)
 * [MetadataTestArg.ReadEntry](#bess.pb.MetadataTestArg.ReadEntry)
 * [MetadataTestArg.UpdateEntry](#bess.pb.MetadataTestArg.UpdateEntry)
 * [MetadataTestArg.WriteEntry](#bess.pb.MetadataTestArg.WriteEntry)
 * [NATArg](#bess.pb.NATArg)
 * [NATArg.Rule](#bess.pb.NATArg.Rule)
 * [NoOpArg](#bess.pb.NoOpArg)
 * [PortIncArg](#bess.pb.PortIncArg)
 * [PortIncCommandSetBurstArg](#bess.pb.PortIncCommandSetBurstArg)
 * [PortOutArg](#bess.pb.PortOutArg)
 * [QueueArg](#bess.pb.QueueArg)
 * [QueueCommandSetBurstArg](#bess.pb.QueueCommandSetBurstArg)
 * [QueueCommandSetSizeArg](#bess.pb.QueueCommandSetSizeArg)
 * [QueueIncArg](#bess.pb.QueueIncArg)
 * [QueueIncCommandSetBurstArg](#bess.pb.QueueIncCommandSetBurstArg)
 * [QueueOutArg](#bess.pb.QueueOutArg)
 * [RandomUpdateArg](#bess.pb.RandomUpdateArg)
 * [RandomUpdateArg.Field](#bess.pb.RandomUpdateArg.Field)
 * [RandomUpdateCommandClearArg](#bess.pb.RandomUpdateCommandClearArg)
 * [RewriteArg](#bess.pb.RewriteArg)
 * [RewriteCommandClearArg](#bess.pb.RewriteCommandClearArg)
 * [RoundRobinArg](#bess.pb.RoundRobinArg)
 * [RoundRobinCommandSetGatesArg](#bess.pb.RoundRobinCommandSetGatesArg)
 * [RoundRobinCommandSetModeArg](#bess.pb.RoundRobinCommandSetModeArg)
 * [SetMetadataArg](#bess.pb.SetMetadataArg)
 * [SetMetadataArg.Attribute](#bess.pb.SetMetadataArg.Attribute)
 * [SinkArg](#bess.pb.SinkArg)
 * [SourceArg](#bess.pb.SourceArg)
 * [SourceCommandSetBurstArg](#bess.pb.SourceCommandSetBurstArg)
 * [SourceCommandSetPktSizeArg](#bess.pb.SourceCommandSetPktSizeArg)
 * [SplitArg](#bess.pb.SplitArg)
 * [TimestampArg](#bess.pb.TimestampArg)
 * [UpdateArg](#bess.pb.UpdateArg)
 * [UpdateArg.Field](#bess.pb.UpdateArg.Field)
 * [UpdateCommandClearArg](#bess.pb.UpdateCommandClearArg)
 * [UrlFilterArg](#bess.pb.UrlFilterArg)
 * [UrlFilterArg.Url](#bess.pb.UrlFilterArg.Url)
 * [VLANPopArg](#bess.pb.VLANPopArg)
 * [VLANPushArg](#bess.pb.VLANPushArg)
 * [VLANSplitArg](#bess.pb.VLANSplitArg)
 * [VXLANDecapArg](#bess.pb.VXLANDecapArg)
 * [VXLANEncapArg](#bess.pb.VXLANEncapArg)
 * [WildcardMatchArg](#bess.pb.WildcardMatchArg)
 * [WildcardMatchArg.Field](#bess.pb.WildcardMatchArg.Field)
 * [WildcardMatchCommandAddArg](#bess.pb.WildcardMatchCommandAddArg)
 * [WildcardMatchCommandClearArg](#bess.pb.WildcardMatchCommandClearArg)
 * [WildcardMatchCommandDeleteArg](#bess.pb.WildcardMatchCommandDeleteArg)
 * [WildcardMatchCommandSetDefaultGateArg](#bess.pb.WildcardMatchCommandSetDefaultGateArg)
* [Scalar Value Types](#scalar-value-types)

<a name="module_msg.proto"/>
<p align="right"><a href="#top">Top</a></p>

## module_msg.proto



<a name="bess.pb.ACLArg"/>
### ACLArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| rules | [ACLArg.Rule](#bess.pb.ACLArg.Rule) | repeated |  |


<a name="bess.pb.ACLArg.Rule"/>
### ACLArg.Rule


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| src_ip | [string](#string) | optional |  |
| dst_ip | [string](#string) | optional |  |
| src_port | [uint32](#uint32) | optional |  |
| dst_port | [uint32](#uint32) | optional |  |
| established | [bool](#bool) | optional |  |
| drop | [bool](#bool) | optional |  |


<a name="bess.pb.BPFArg"/>
### BPFArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| filters | [BPFArg.Filter](#bess.pb.BPFArg.Filter) | repeated |  |


<a name="bess.pb.BPFArg.Filter"/>
### BPFArg.Filter


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| priority | [int64](#int64) | optional |  |
| filter | [string](#string) | optional |  |
| gate | [int64](#int64) | optional |  |


<a name="bess.pb.BPFCommandClearArg"/>
### BPFCommandClearArg
The BPF module has a command `clear()` that takes no parameters.
Example in bessctl:
    filter::BPF("src port 80")
    filter.clear()
This command removes all filters from the module.

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.BufferArg"/>
### BufferArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.BypassArg"/>
### BypassArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.DumpArg"/>
### DumpArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| interval | [double](#double) | optional |  |


<a name="bess.pb.EtherEncapArg"/>
### EtherEncapArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.ExactMatchArg"/>
### ExactMatchArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| fields | [ExactMatchArg.Field](#bess.pb.ExactMatchArg.Field) | repeated |  |


<a name="bess.pb.ExactMatchArg.Field"/>
### ExactMatchArg.Field


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| size | [uint64](#uint64) | optional |  |
| mask | [uint64](#uint64) | optional |  |
| name | [string](#string) | optional |  |
| offset | [int64](#int64) | optional |  |


<a name="bess.pb.ExactMatchCommandAddArg"/>
### ExactMatchCommandAddArg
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


<a name="bess.pb.ExactMatchCommandClearArg"/>
### ExactMatchCommandClearArg
The ExactMatch module has a command `clear()` which takes no parameters.
This command removes all rules from the ExactMatch module.

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.ExactMatchCommandDeleteArg"/>
### ExactMatchCommandDeleteArg
The ExactMatch module has a command `delete(...)` which deletes an existing rule.
Example use: `delete(fields=[aton('12.3.4.5'), aton('5.4.3.2')])`

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| fields | [bytes](#bytes) | repeated | The field values for the rule to be deleted. |


<a name="bess.pb.ExactMatchCommandSetDefaultGateArg"/>
### ExactMatchCommandSetDefaultGateArg
The ExactMatch module has a command `setDefaultGate(...)` which takes one parameter.
This command routes all traffic which does _not_ match a rule to a specified gate.
Example use in bessctl: `setDefaultGate(gate=2)`

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| gate | [uint64](#uint64) | optional | The gate number to send the default traffic out. |


<a name="bess.pb.FlowGenArg"/>
### FlowGenArg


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


<a name="bess.pb.GenericDecapArg"/>
### GenericDecapArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| bytes | [uint64](#uint64) | optional |  |


<a name="bess.pb.GenericEncapArg"/>
### GenericEncapArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| fields | [GenericEncapArg.Field](#bess.pb.GenericEncapArg.Field) | repeated |  |


<a name="bess.pb.GenericEncapArg.Field"/>
### GenericEncapArg.Field


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| size | [uint64](#uint64) | optional |  |
| attr_name | [string](#string) | optional |  |
| value | [uint64](#uint64) | optional |  |


<a name="bess.pb.HashLBArg"/>
### HashLBArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| gates | [int64](#int64) | repeated |  |
| mode | [string](#string) | optional |  |


<a name="bess.pb.HashLBCommandSetGatesArg"/>
### HashLBCommandSetGatesArg
The HashLB module has a command `setGates(...)` which takes one parameter.
This function takes in a list of gate numbers to send hashed traffic out over.
Example use in bessctl: `lb.setGates(gates=[0,1,2,3])`

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| gates | [int64](#int64) | repeated | A list of gate numbers to load balance traffic over |


<a name="bess.pb.HashLBCommandSetModeArg"/>
### HashLBCommandSetModeArg
The HashLB module has a command `setMode(...)` which takes one parameter.
The mode specifies whether the load balancer will hash over the src/dest ethernet header (l2),
over the src/dest IP addresses (l3), or over the flow 5-tuple (l4).
Example use in bessctl: `lb.setMode('l2')`

| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| mode | [string](#string) | optional | What fields to hash over, l1, l2, or l3 are only valid values. |


<a name="bess.pb.IPEncapArg"/>
### IPEncapArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.IPLookupArg"/>
### IPLookupArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.IPLookupCommandAddArg"/>
### IPLookupCommandAddArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| prefix | [string](#string) | optional |  |
| prefix_len | [uint64](#uint64) | optional |  |
| gate | [uint64](#uint64) | optional |  |


<a name="bess.pb.IPLookupCommandClearArg"/>
### IPLookupCommandClearArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.L2ForwardArg"/>
### L2ForwardArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| size | [int64](#int64) | optional |  |
| bucket | [int64](#int64) | optional |  |


<a name="bess.pb.L2ForwardCommandAddArg"/>
### L2ForwardCommandAddArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| entries | [L2ForwardCommandAddArg.Entry](#bess.pb.L2ForwardCommandAddArg.Entry) | repeated |  |


<a name="bess.pb.L2ForwardCommandAddArg.Entry"/>
### L2ForwardCommandAddArg.Entry


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| addr | [string](#string) | optional |  |
| gate | [int64](#int64) | optional |  |


<a name="bess.pb.L2ForwardCommandDeleteArg"/>
### L2ForwardCommandDeleteArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| addrs | [string](#string) | repeated |  |


<a name="bess.pb.L2ForwardCommandLookupArg"/>
### L2ForwardCommandLookupArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| addrs | [string](#string) | repeated |  |


<a name="bess.pb.L2ForwardCommandLookupResponse"/>
### L2ForwardCommandLookupResponse


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| gates | [uint64](#uint64) | repeated |  |


<a name="bess.pb.L2ForwardCommandPopulateArg"/>
### L2ForwardCommandPopulateArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| base | [string](#string) | optional |  |
| count | [int64](#int64) | optional |  |
| gate_count | [int64](#int64) | optional |  |


<a name="bess.pb.L2ForwardCommandSetDefaultGateArg"/>
### L2ForwardCommandSetDefaultGateArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| gate | [int64](#int64) | optional |  |


<a name="bess.pb.MACSwapArg"/>
### MACSwapArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.MeasureArg"/>
### MeasureArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| warmup | [int64](#int64) | optional |  |


<a name="bess.pb.MeasureCommandGetSummaryArg"/>
### MeasureCommandGetSummaryArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.MeasureCommandGetSummaryResponse"/>
### MeasureCommandGetSummaryResponse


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


<a name="bess.pb.MergeArg"/>
### MergeArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.MetadataTestArg"/>
### MetadataTestArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| read | [MetadataTestArg.ReadEntry](#bess.pb.MetadataTestArg.ReadEntry) | repeated |  |
| write | [MetadataTestArg.WriteEntry](#bess.pb.MetadataTestArg.WriteEntry) | repeated |  |
| update | [MetadataTestArg.UpdateEntry](#bess.pb.MetadataTestArg.UpdateEntry) | repeated |  |


<a name="bess.pb.MetadataTestArg.ReadEntry"/>
### MetadataTestArg.ReadEntry


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) | optional |  |
| value | [int64](#int64) | optional |  |


<a name="bess.pb.MetadataTestArg.UpdateEntry"/>
### MetadataTestArg.UpdateEntry


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) | optional |  |
| value | [int64](#int64) | optional |  |


<a name="bess.pb.MetadataTestArg.WriteEntry"/>
### MetadataTestArg.WriteEntry


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) | optional |  |
| value | [int64](#int64) | optional |  |


<a name="bess.pb.NATArg"/>
### NATArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| rules | [NATArg.Rule](#bess.pb.NATArg.Rule) | repeated |  |


<a name="bess.pb.NATArg.Rule"/>
### NATArg.Rule


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| internal_addr_block | [string](#string) | optional |  |
| external_addr_block | [string](#string) | optional |  |


<a name="bess.pb.NoOpArg"/>
### NoOpArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.PortIncArg"/>
### PortIncArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| port | [string](#string) | optional |  |
| burst | [int64](#int64) | optional |  |
| prefetch | [bool](#bool) | optional |  |


<a name="bess.pb.PortIncCommandSetBurstArg"/>
### PortIncCommandSetBurstArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| burst | [int64](#int64) | optional |  |


<a name="bess.pb.PortOutArg"/>
### PortOutArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| port | [string](#string) | optional |  |


<a name="bess.pb.QueueArg"/>
### QueueArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| size | [uint64](#uint64) | optional |  |
| burst | [int64](#int64) | optional |  |
| prefetch | [bool](#bool) | optional |  |


<a name="bess.pb.QueueCommandSetBurstArg"/>
### QueueCommandSetBurstArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| burst | [int64](#int64) | optional |  |


<a name="bess.pb.QueueCommandSetSizeArg"/>
### QueueCommandSetSizeArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| size | [uint64](#uint64) | optional |  |


<a name="bess.pb.QueueIncArg"/>
### QueueIncArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| port | [string](#string) | optional |  |
| qid | [uint64](#uint64) | optional |  |
| burst | [int64](#int64) | optional |  |
| prefetch | [bool](#bool) | optional |  |


<a name="bess.pb.QueueIncCommandSetBurstArg"/>
### QueueIncCommandSetBurstArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| burst | [int64](#int64) | optional |  |


<a name="bess.pb.QueueOutArg"/>
### QueueOutArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| port | [string](#string) | optional |  |
| qid | [uint64](#uint64) | optional |  |


<a name="bess.pb.RandomUpdateArg"/>
### RandomUpdateArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| fields | [RandomUpdateArg.Field](#bess.pb.RandomUpdateArg.Field) | repeated |  |


<a name="bess.pb.RandomUpdateArg.Field"/>
### RandomUpdateArg.Field


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| offset | [int64](#int64) | optional |  |
| size | [uint64](#uint64) | optional |  |
| min | [uint64](#uint64) | optional |  |
| max | [uint64](#uint64) | optional |  |


<a name="bess.pb.RandomUpdateCommandClearArg"/>
### RandomUpdateCommandClearArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.RewriteArg"/>
### RewriteArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| templates | [bytes](#bytes) | repeated |  |


<a name="bess.pb.RewriteCommandClearArg"/>
### RewriteCommandClearArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.RoundRobinArg"/>
### RoundRobinArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| gates | [int64](#int64) | repeated |  |
| mode | [string](#string) | optional |  |


<a name="bess.pb.RoundRobinCommandSetGatesArg"/>
### RoundRobinCommandSetGatesArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| gates | [int64](#int64) | repeated |  |


<a name="bess.pb.RoundRobinCommandSetModeArg"/>
### RoundRobinCommandSetModeArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| mode | [string](#string) | optional |  |


<a name="bess.pb.SetMetadataArg"/>
### SetMetadataArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| attrs | [SetMetadataArg.Attribute](#bess.pb.SetMetadataArg.Attribute) | repeated |  |


<a name="bess.pb.SetMetadataArg.Attribute"/>
### SetMetadataArg.Attribute


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) | optional |  |
| size | [uint64](#uint64) | optional |  |
| value_int | [uint64](#uint64) | optional |  |
| value_bin | [bytes](#bytes) | optional |  |
| offset | [int64](#int64) | optional |  |


<a name="bess.pb.SinkArg"/>
### SinkArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.SourceArg"/>
### SourceArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| pkt_size | [uint64](#uint64) | optional |  |
| burst | [uint64](#uint64) | optional |  |


<a name="bess.pb.SourceCommandSetBurstArg"/>
### SourceCommandSetBurstArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| burst | [uint64](#uint64) | optional |  |


<a name="bess.pb.SourceCommandSetPktSizeArg"/>
### SourceCommandSetPktSizeArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| pkt_size | [uint64](#uint64) | optional |  |


<a name="bess.pb.SplitArg"/>
### SplitArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| size | [uint64](#uint64) | optional |  |
| name | [string](#string) | optional |  |
| offset | [int64](#int64) | optional |  |


<a name="bess.pb.TimestampArg"/>
### TimestampArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.UpdateArg"/>
### UpdateArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| fields | [UpdateArg.Field](#bess.pb.UpdateArg.Field) | repeated |  |


<a name="bess.pb.UpdateArg.Field"/>
### UpdateArg.Field


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| offset | [int64](#int64) | optional |  |
| size | [uint64](#uint64) | optional |  |
| value | [uint64](#uint64) | optional |  |


<a name="bess.pb.UpdateCommandClearArg"/>
### UpdateCommandClearArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.UrlFilterArg"/>
### UrlFilterArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| blacklist | [UrlFilterArg.Url](#bess.pb.UrlFilterArg.Url) | repeated |  |


<a name="bess.pb.UrlFilterArg.Url"/>
### UrlFilterArg.Url


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| host | [string](#string) | optional |  |
| path | [string](#string) | optional |  |


<a name="bess.pb.VLANPopArg"/>
### VLANPopArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.VLANPushArg"/>
### VLANPushArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| tci | [uint64](#uint64) | optional |  |


<a name="bess.pb.VLANSplitArg"/>
### VLANSplitArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.VXLANDecapArg"/>
### VXLANDecapArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.VXLANEncapArg"/>
### VXLANEncapArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| dstport | [uint64](#uint64) | optional |  |


<a name="bess.pb.WildcardMatchArg"/>
### WildcardMatchArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| fields | [WildcardMatchArg.Field](#bess.pb.WildcardMatchArg.Field) | repeated |  |


<a name="bess.pb.WildcardMatchArg.Field"/>
### WildcardMatchArg.Field


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| size | [uint64](#uint64) | optional |  |
| offset | [uint64](#uint64) | optional |  |
| attribute | [string](#string) | optional |  |


<a name="bess.pb.WildcardMatchCommandAddArg"/>
### WildcardMatchCommandAddArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| gate | [uint64](#uint64) | optional |  |
| priority | [int64](#int64) | optional |  |
| values | [uint64](#uint64) | repeated |  |
| masks | [uint64](#uint64) | repeated |  |


<a name="bess.pb.WildcardMatchCommandClearArg"/>
### WildcardMatchCommandClearArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |


<a name="bess.pb.WildcardMatchCommandDeleteArg"/>
### WildcardMatchCommandDeleteArg


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| values | [uint64](#uint64) | repeated |  |
| masks | [uint64](#uint64) | repeated |  |


<a name="bess.pb.WildcardMatchCommandSetDefaultGateArg"/>
### WildcardMatchCommandSetDefaultGateArg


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