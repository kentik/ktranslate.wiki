Download the ktranslate image:

```
docker pull kentik/ktranslate:v2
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
