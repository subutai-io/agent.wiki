#### List
_Important: See Version 8 section below_


`list [options]` - lists Subutai instances

Options:

    --container, -c	  containers only
    --template, -t	  templates only
    --info, -i	      detailed container info
    --parent, -p	  with parent

Examples:

    subutai list -i
    subutai list -t -p


#### Version 8
Since agent version 8, format of **list** command changed:

    subutai list info / subutai list i
    subutai list all / subutai list a
    subutai list containers / subutai list c
    subutai list templates / subutai list t
    subutai list info -n foo
    subutai list a -p

Description:

The list command shows a listing of Subutai instances with information such as IP address, parent template, etc.

<!--
PARENT_PATH: /CLI
ORIGIN: github
-->

