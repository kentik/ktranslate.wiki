# AWS VPC Flow Logs

This setup will send [flow logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html) from AWS to New Relic. 

It uses the [ktranslate](https://hub.docker.com/r/kentik/ktranslate) docker image as a Lambda function to do so. 

Steps:

1) Enable VPC logs into an S3 bucket. Follow these [instructions](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs-s3.html#flow-logs-s3-create-flow-log). 

`Note:` Ensure that if using a custom format, the version field is added.

`Note:` For better graphs, ensure that the `vpc-id` field is selected.

2) Create a private ECR registry and upload the kentik/ktranslate:v2arm64 image here. For example, assuming your account ID is `451031991406` and you wish to operate in the `us-east-1` region:

```
docker pull kentik/ktranslate:v2arm64
docker tag kentik/ktranslate:v2arm64 451031991406.dkr.ecr.us-east-1.amazonaws.com/ktranslate:v2arm64
docker push 451031991406.dkr.ecr.us-east-1.amazonaws.com/ktranslate:v2arm64
```
`Note:` This image is an arm64 based image, not x86. Use `kentik/ktranslate:v2` if you prefer a x86 based image. Both images have the same code. 

Further instructions are [here](https://docs.aws.amazon.com/AmazonECR/latest/userguide/getting-started-cli.html).

3) Create a Lambda function from the uploaded ECR image. You only need to set the following environmental variables:

|               Variable Name              |                                       Value                                       |
|:--------------------------------------:|:---------------------------------------------------------------------------------------:|
| AWS_IS_LAMBDA |	TRUE |
| KENTIK_MODE	| nr1.vpc.lambda |
| KENTIK_VPC	| aws |
| NEW_RELIC_API_KEY	| $NR_INSIGHTS_INSERT_KEY |
| NR_ACCOUNT_ID |	$NR_ACCOUNT_ID |
| KENTIK_SAMPLE_RATE | 1 |
| KENTIK_LOG_LEVEL | info |

Also set the `Timeout` to 20 seconds. 

4) Grant [permissions](https://aws.amazon.com/premiumsupport/knowledge-center/lambda-execution-role-s3-bucket/) to this lambda. Ensure that the role it runs on has `AmazonS3ReadOnlyAccess` for the S3 bucket you are targeting. 

5) Create a trigger so that the function runs on every PUT and POST of an object into your S3 bucket. Instructions are [here](https://docs.aws.amazon.com/lambda/latest/dg/with-s3-example.html).

6) Watch events come into New Relic into the KFlow table. A query to see this data is:

```
SELECT * FROM KFlow where provider = 'kentik-vpc' SINCE 30 MINUTES AGO 
```
