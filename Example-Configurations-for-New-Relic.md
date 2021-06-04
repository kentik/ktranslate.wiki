# Pre-reqs

Validate you have `docker` installed and running ([docs](https://docs.docker.com/engine/install/))

```bash
docker version --format '{{.Server.Version}}'
```

Validate you have a non-root user available in the `docker` group ([docs](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user))

```shell
/etc/group -e "docker"
```

Get your New Relic [Account ID](https://docs.newrelic.com/docs/accounts/accounts-billing/account-setup/account-id/) and [Insights Insert Key](https://docs.newrelic.com/docs/apis/intro-apis/new-relic-api-keys/#insights-insert-key), replacing `$NR_INSIGHTS_INSERT_KEY` and `$NR_ACCOUNT_ID` in these commands, respectively.

# Listen for Netflow directly and send to New Relic: 

## Step 1

Download the ktranslate image from dockerhub: 

```shell
docker pull kentik/ktranslate:v2
```

## Step 2

Select which type of flow you want to listen to. Options are ipfix, netflow5, netflow9, sflow.

## Step 3

Start `ktranslate` to run in background and listen for flow. By default, ktranslate listens for flow on port 9995. 

```
docker run --name ktranslate --net=host -d \
  -e NEW_RELIC_API_KEY=$NR_INSIGHTS_INSERT_KEY \
  kentik/ktranslate:v2 \
    -nr_account_id=$NR_ACCOUNT_ID \
    -nf.source=ipfix \
    nr1.flow
```

Change the port with the flag `--nf.port=2055` for example.

## Advanced Options:

* `--nf.workers=2` -- set this to allow ktranslate to process higher volumes of flow. A rule of thumb is 1 worker for every 4k FPS of flow sent.
* `--sample_rate=100` -- set this to change the default sample rate at which flows are passed to NR events.  

# Pull data from AWS vpc logs directly and send to New Relic:

## Step 1

Create a vpc log export sending logs to an S3 bucket.

https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs-s3.html

Note: you _must_ send the version field in the log. Any other field elements are optional. 

## Step 2

Enable notification of new objects in this bucket going to a sqs Queue. 

https://docs.aws.amazon.com/AmazonS3/latest/userguide/NotificationHowTo.html

Replace $AWS_QUEUE with the created Queue's URL. For example, https://sqs.us-east-1.amazonaws.com/ACCOUNT_ID/Q_NAME

## Step 3

Create a role which can view objects in this bucket and list EC2 instances.

Replace $AWS_ROLE with this role. 

Replace $REGIONS with a set of AWS regions to look for EC2 instances in. Defaults to us-east-1. Comma separate regions to add multiple ones (us-east-1,us-east-2). The created role must have read only EC2 permissions for these regions. 

## Step 4

Run ktranslate inside of AWS like:

```
docker run --name ktranslate -d \
  -e NEW_RELIC_API_KEY=$NR_INSIGHTS_INSERT_KEY \
  -p 8083:8083 \
  kentik/ktranslate:v2 \
    -nr_account_id=$NR_ACCOUNT_ID \
    -vpc=aws \
    -sqs_name=$AWS_QUEUE \
    -iam_role=$AWS_ROLE \
    -aws_regions=$REGIONS \
    nr1.vpc
```

To scale to high volumns, create multiple instances of ktranslate all reading from the same queue. 
