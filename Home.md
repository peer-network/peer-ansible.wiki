# Welcome to the peer-ansible wiki!


The wiki will help with extra settings and information on the needed tools needed for infrastructure for OVH & Peer
There are a lot of steps that need to be codified in the process of installing and configuring the needed environments for Peer.

## Basic VM Layout

```
VMID:      Name:          CPUs: MEM(GB): OS Size: Data Size:  Internal IP:    
X01 "peer-_prod_-frontend"   1  1  20   0     "192.168.1.120" 
X02 "peer-_prod_-admin"      1  1  20   0     "192.168.1.50" 
X03 "peer-_prod_-backend"    5 32  50   1000  "192.168.1.200"
X04 "peer-_prod_-bastion"    1  1  20   0     "192.168.1.10" 
X05 "peer-_prod_-website"    1  1  20   0     "192.168.1.110"
X06 "peer-_prod_-database"   3 16  20   1000  "192.168.1.210"
```




