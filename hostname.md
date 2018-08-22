#### Hostname 
_Important: See Version 8 section below_

`hostname <container name> <new name>` - sets the hostname of a container

`hostname <new RH name>` - sets the hostname of a RH

Example:

    subutai hostname container1 c1

    subutai hostname RH1


#### Version 8
Since agent version 8, **hostname** command format changed to:
    
    subutai hostname rh my-rh-1

    subutai hostname con container1 my-c1

Description:

Hostname command changes container or RH configs to apply a new name for the it. Used for internal purposes.

<!--
PARENT_PATH: /CLI
ORIGIN: github
-->

