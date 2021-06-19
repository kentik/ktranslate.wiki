# Summary

* Explain some components, including why you'd want SSL
* -kentik_email field (optional)
* -how to get new relic api key
* -how to get nr account id

# Pre-reqs

* Linux host
* Access to internet
* Docker running

# Installation

Download the ktranslate image:

```
docker pull kentik/ktranslate:v2
```



Send flow data with: 

```
docker run \
 -e NEW_RELIC_API_KEY=NRII-$NR_TOKEN \
 -e KENTIK_API_TOKEN=$KENTIK_TOKEN \
 -p 8082:8082 \
 kentik/ktranslate:v2 \
  -nr_account_id $NR_ACCOUNT_ID \
  -kentik_email me@foo.com \
  -metrics=jchf \
  -tee_logs=true \
  nr1.flow
```

**_Do we want to use -name?_**

**_sample output_**


Send VPC logs to New Relic with:

```
docker run \
 -e NEW_RELIC_API_KEY=NRII-$NR_TOKEN \
 -e KENTIK_API_TOKEN=$KENTIK_TOKEN \
 -p 8082:8082 \
 kentik/ktranslate:v2 \
  -nr_account_id $NR_ACCOUNT_ID \
  -metrics=jchf \
  -tee_logs=true \
  -kentik_email me@foo.com \
  nr1.vpc
```

Optional: generate SSL cert files via Lets Encrypt or other service. 
An example using [Certbot](https://certbot.eff.org/lets-encrypt) would be `sudo certbot certonly --standalone`. 

Run ktranslate, writing out into the influx format:

```
docker run \
 -v /etc/letsencrypt/live/$MYHOST:/ssl \
 -p 8082:8082
 kentik/ktranslate:v2 \
 -format influx \
 -log_level=info \
 -ssl_cert_file /ssl/fullchain.pem \
 -ssl_key_file /ssl/privkey.pem 
```

Point firehose at this endpoint:

https://kb.kentik.com/v0/Fc19.htm#Fc19-Firehose_Data_Sources

And you should see output. Next steps include sending data into New Relic. 

