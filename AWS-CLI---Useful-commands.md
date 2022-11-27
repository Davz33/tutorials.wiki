## S3
### Set up new S3 bucket
`aws s3 mb s3://mynews3bucket`
### Copy a file into a S3 bucket
`aws s3 cp /etc/README.md s3://mynews3bucket`
### List all S3 buckets
`aws s3 ls`
### List all files in S3 bucket
`aws s3 ls s3://mynews3bucket`