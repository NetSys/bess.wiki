To hook up a physical NIC to BESS, first ensure that you have completed the [instructions for using dpdk pmd with physical ports](https://github.com/NetSys/bess/blob/develop/docs/howtorun.md#using-dpdk-pmd-for-physical-ports-optional)

Then in bessctl

    localhost:10514 $ add port PMD P pci='06:00.0'