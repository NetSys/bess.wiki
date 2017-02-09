# Host Configuration 

BESS runs best under Ubuntu 16.04 LTS with Linux kernel 4.4.0 x86_64. It's easiest to start with a fresh install of the operating system. If you're just looking to play around with BESS and get started, many developers run BESS inside of a virtual machine. A known-good configuration is running in VirtualBox with a fresh Ubuntu 16.04 install. Make sure your VM has at least two vcpus and 5GB of memory.

# Clone BESS

Once you have your host configured, go ahead and clone the BESS codebase and cd to the new directory:

    https://github.com/NetSys/bess.git
    cd bess/

# Install dependencies

BESS conveniently comes with all of its dependencies bundled in an ansible script -- all you have to do is run the script and it will set everything up. A warning: the script will aggressively replace any conflicting packages (this is why we recommend a fresh install). Here's what to run in your shell:
    
    sudo apt-get install -y software-properties-common
    sudo apt-add-repository -y ppa:ansible/ansible
    sudo apt-get update
    sudo apt-get install -y ansible
    ansible-playbook --ask-become-pass ansible-playbook.yml
    sudo reboot