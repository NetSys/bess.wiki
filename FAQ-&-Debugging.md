This document is new and will be edited as questions come in. If one of your questions isn't answered, try submitting a new [issue](https://github.com/NetSys/bess/issues). 

### Where are logs and error messages stored?

Look in /tmp/bessd.INFO, /tmp/bessd.WARNING, and /tmp/bessd.ERROR

### My pipeline isn’t providing the right output. How do I tap the packets being forwarded in BESS?

BESS supports tcpdump on all module output gates. To do this, type “tcpdump (MODULE) (GATE NUMBER) (any tcpdump flags/args you want)” in bessctl. 
