It's a good idea to set up a secondary resolver in case you need to take down the primary for some reason.

# CDNS configuration

CDNS supports zone transfers to a secondary server if you set `CDNS_ALLOW_ZONE_TRANSFER_TO`. 

Example: If you have a secondary and tertiary resolver running at 192.168.1.3 and 192.168.1.4...

```
CDNS_ALLOW_ZONE_TRANSFER_TO=192.168.1.3,192.168.1.4
```

# Secondary resolver configuration

Running BIND is a good option. All you need it to do is mirror your CDNS records, so you won't have to touch it post-setup.

ComfyDNS supplies a pre-configured docker container for a bind9 that will serve one zone via zone transfer. 

`docker pull comfydns/comfydns-axfr:latest`

Suggested docker run CLI:

This supposes you run your CDNS server on 192.168.1.2.

```
docker run -it --name comfydns-axfr \
  -p 53:53/tcp \
  -p 53:53/udp \
  -e CDNS_IP=192.168.1.2 \
  -e ZONE_NAME=myzone \
  -e ALLOW_RECURSION_FOR_SUBNET=192.168.0.0/16 \
  comfydns/comfydns-axfr:latest
```

# More than one zone or advanced setup

Don't feel constrained by the `comfydns/comfydns-axfr` container. Feel free to pop out to your own BIND config if your usage is more advanced.

This is the template `comfydns-axfr` uses, for reference: https://github.com/jmhertlein/comfydns/blob/master/deploy/axfr/named.conf.template