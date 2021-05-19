### Listen for Netflow directly and send to New Relic: 

```
docker run --name ktranslate --net=host -d \
  -e NEW_RELIC_API_KEY=$NR_TOKEN \
  kentik/ktranslate:v2 \
    -nr_account_id $NR_ACCOUNT_ID \
    -nf.source ipfix \
    nr1.flow
```

### Pull data from AWS vpc logs directly and send to New Relic:

1) Create a vpc log export sending logs to an S3 bucket.
2) Enable notification of new objects in this bucket going to a sqs Queue. 
3) Create a role which can view objects in this bucket and list EC2 instances.
4) Run with:

```
docker run --name ktranslate -d \
  -e NEW_RELIC_API_KEY=$NR_TOKEN \
  -p 8083:8083 \
  kentik/ktranslate:v2 \
    -nr_account_id $NR_ACCOUNT_ID \
    -vpc aws \
    -sqs_name https://sqs.us-east-1.amazonaws.com/ACCOUNT_ID/QName \
    -iam_role arn:aws:iam::ACCONT_ID:role/NAME \
    -aws_regions us-east-1,us-east-2 \
    nr1.vpc
```