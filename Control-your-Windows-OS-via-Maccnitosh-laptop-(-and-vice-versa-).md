# Premises
The machine you want to connect and control should belong to the same LAN, i.e. you should be able to locally connect between them without accessing internet.  _(Virtualized LAN might be a possible turnaround to run the following steps over long distance, but I haven't explored that yet and don't know whether it works.)_

## Install Barrier
You'll find the last release [here](https://github.com/debauchee/barrier/releases).  
You need to install OS-specific versions on all the machines you want to connect.

# Devices setup
In Barrier, the controlling device is referred to as servers, the controlled ones as client.  
Based on that, you should open up the Barrier application and select the right mode on each of the machines you want to connect.  
1. Keep SSL Fingerprint option disabled, as we'll run a first timer to check whether the whole system is running properly.  
2. Go to the 