Download the ktranslate image: 

`docker pull kentik/ktranslate:v2`

Discover SNMP devices:

```
docker run -d --name ktranslate --rm --net=host \
  -v `pwd`/snmp.yaml:/snmp.yaml \
  kentik/ktranslate:v2 \
    -snmp /snmp.yaml \
    -log_level info \
    -snmp_discovery true 
```

Run polling:

```
docker run -d --name ktranslate --rm --net=host \
  -e KENTIK_API_TOKEN=$KENTIK_TOKEN \
  -v `pwd`/snmp.yaml:/snmp.yaml \
  kentik/ktranslate:v2 \
    -snmp /snmp.yaml \
    -log_level info \
    -format json \
    -api_email  me@foo.com
```
