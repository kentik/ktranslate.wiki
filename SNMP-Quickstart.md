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
  -e NEW_RELIC_API_KEY=NRII-$NR_TOKEN  \
  -e KENTIK_API_TOKEN=$KENTIK_TOKEN \ 
  -v `pwd`/snmp.yaml:/snmp.yaml \
  kentik/ktranslate:v2 \
    -snmp /snmp.yaml \
    -compression gzip \
    -sinks new_relic \
    -nr_account_id $NR_ACCOUNT_ID \
    -log_level info \
    -format new_relic_metric \
    -email  me@foo.com
```
