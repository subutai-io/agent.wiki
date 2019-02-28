# Backup

Allows to backup container and recreate it later on.

```
usage: subutai backup [<flags>] <container>

Manage container backups

Flags:
  -h, --help   Show context-sensitive help (also try --help-long and
               --help-man).
  -d, --debug  Set log level to DEBUG
      --destination="/var/cache/subutai"  
               Destination directory

Args:
  <container>  container to backup
```

Example:
#### backup
```

subutai backup foo
INFO[2019-02-27 12:17:51] foo stopped                                  
INFO[2019-02-27 12:17:52] foo got backed up to /var/cache/subutai/foo.tar.gz 
INFO[2019-02-27 12:17:52] foo started 

```
#### Parameters

- Argument `container` name of container to create backup of (required)
- Parameter `--destination` directory where {container-name}.tar.gz backup archive will be saved (optional)


#### recreate
```
subutai clone debian-stretch bar --backup /var/cache/subutai/foo.tar.gz
INFO[2019-02-27 12:19:00] bar started                                  
INFO[2019-02-27 12:19:00] bar with ID 27363612D39C310F64E4EECB4B6B5C687AD228D5 successfully cloned 
```

#### Parameters

- Parameter `--backup` path to backup file to recreate container from (optional)


<!--
PARENT_PATH: /CLI
ORIGIN: github
-->