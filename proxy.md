
# Proxy

Allows to create a reverse proxy on RH exposing a port to outside. 
The binding uses NGINX web server to proxy the traffic. It supports http/https/tcp/udp protocols.

`usage: subutai proxy <command> [<args> ...]`

Options:
```
  proxy create --protocol=PROTOCOL --port=PORT --tag=TAG [<flags>]
    Create proxy

  proxy list [<flags>]
    List proxies

  proxy remove --tag=TAG
    Remove proxy

  proxy server add --tag=TAG --server=SERVER
    Add proxied server

  proxy server remove --tag=TAG --server=SERVER
    Remove proxied server

  proxy server list --tag=TAG
    List servers for proxy
```

Example:
```
subutai proxy create -t https-test.com-443 -p https -e 443 -n test.com -c /path/to/cert

subutai proxy srv add -t https-test.com-443 -s 172.1.2.3:4444
```
