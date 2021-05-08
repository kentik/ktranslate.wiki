Download the ktranslate image: 

`docker pull kentik/ktranslate:v2`

Pull out SNMP config file:

```
docker run --rm -v `pwd`:/tmp --entrypoint cp kentik/ktranslate:v2 /etc/snmp-base.yaml /tmp/
```

Edit the file snmp-base.yaml, setting `cidrs:` and `default_communities:` to be correct for your network.

Discover SNMP devices:

```
docker run -ti --name ktranslate --rm --net=host \
  -v `pwd`/snmp-base.yaml:/snmp-base.yaml \
  kentik/ktranslate:v2 \
    -snmp /snmp-base.yaml \
    -log_level info \
    -snmp_discovery true
```

Run polling:

```
docker run -ti --name ktranslate --rm --net=host \
  -e KENTIK_API_TOKEN=$KENTIK_TOKEN \
  -v `pwd`/snmp-base.yaml:/snmp-base.yaml \
  kentik/ktranslate:v2 \
    -snmp /snmp-base.yaml \
    -log_level info \
    -format json \
    -kentik_email me@foo.com
```
