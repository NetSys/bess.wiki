In terminal A, run the BESS control shell and add a new port

    $ bessctrl
    localhost:10514 $ add port vhost_user p0 

This will create a BESS port which is exposed through `/tmp/sn_..._p0`

In terminal B, launch the VM

