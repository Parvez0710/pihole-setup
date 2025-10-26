# My Pi-hole Server Setup on Ubuntu

This is my documentation for setting up Pi-hole which is a netwrk_wide ad blocker on a Ubuntu Vm.

## 1. Installation

1) I ran Ubuntu on VMware Workstation
2) Ran 'sudo apt update && sudo apt upgrade'
3) Installed 'curl' which i had missed to install earlier
4) Ran the Pi-hole installer command in the terminal

## 2. Static IP Configuration

Pi-hole needs a static IP to begin with.I had to edit my netpaln file(NOTE: Do have a Backup before editting)
'sudo nano /etc/netplan/50-cloud-init.yaml'.

I ran into 'INVALID YAML' several times, before finally setting my static ip to '192.168.106.129'.

## 3. Router Configuration
 
This is the final set where I need to log in to my router.
* **Router IP:** '192.168.106.1'
* **Pi-hole IP:** '192.168.106.129'
I had major issues while firefox kept forcing me on 'https:' instead of 'http:'
The solution i came up with was to use "Chromium Browser" which is a open souce browser.

Inside the router, I set the primary DNS to the Pi-hole's IP.
