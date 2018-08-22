#### Vxlan
_Important: See Version 8 section below_


`subutai vxlan <options> <arguments>` - manage VXLAN tunnels

Options:

    --create, -c value      Create VXLAN tunnel
    --delete, -d value      Delete VXLAN tunnel
    --list, -l              List VXLAN tunnels
    --remoteip, -r value    VXLAN tunnel remote IP
    --vlan, --vl value      Tunnel VLAN
    --vni, -v value         VXLAN tunnel VNI

Example:

    subutai vxlan --create vxlan1 --remoteip 10.220.22.2 --vlan 100 --vni 12345


#### Version 8
Since agent version 8, format of **vxlan** command changed:

    subutai vxlan add vxlan1 --remoteip 10.220.22.2 --vlan 100 --vni 12345
    
    subutai vxlan list

    subutai vxlan rm vxlan1



Description:

Subutai VXLAN is network layer built on top of P2P swarms and intended to be environment communication bridges between physically separate hosts. Each Subutai environment has its own separate VXLAN tunnel so all internal network traffic goes through isolated channels, doesn't matter if environment located on single peer or distributed between multiple peers.   

![Subutai network layers](https://cloud.githubusercontent.com/assets/13515865/19625492/fc15aee6-993b-11e6-8676-f81490d805b7.png)

<!--
PARENT_PATH: /CLI
ORIGIN: github
-->

