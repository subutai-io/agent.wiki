#### Info

`subutai info <options> <hostname>` - get information about host system

Options:

    ipaddr    Shows host external IP address
    system    System common information
    quota     Container's resource quota 
    ports     Used ports
    os        Operational System name
    id        GPG fingerprint
    du        Disk Usage
   
Example:

    subutai info system localhost

Description:

The info command's purposed is to display common system information, such as external IP address to access the container host, quotas, its CPU model, RAM size, etc. It's mainly used for internal SS needs. 

<!--
PARENT_PATH: /CLI
ORIGIN: github
-->

