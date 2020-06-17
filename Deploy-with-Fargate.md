After having configured the cluster that will work with [fargate](https://aws.amazon.com/fargate/?nc1=h_ls) we will have to add the environment variables so that our [fargate_deploy.sh](https://github.com/sunlight-is/huginn/blob/292d95e5ebc8b482f31da07e7d022686c394d862/fargate_deploy.sh) script works.

```bash
# Name of the image that we will build locally
export DOCKER_IMAGE=sunlight/huginn

# AWS profile to authenticate with via aws client
export AWS_PROFILE=default

# Region in which our cluster is located
export AWS_REGION=us-east-1

# Repository in AWS to which we will upload our docker image.
export AWS_URI_REPOSITORY=409265976882.dkr.ecr.us-east-1.amazonaws.com/huginn

# Name of our cluster in AWS
export AWS_CLUSTER=huginn

# Name of the fargate service in our cluster
export AWS_SERVICE=huginn-service
```

to execute a deploy we just have to run.

```
./fargate_deploy.sh
```