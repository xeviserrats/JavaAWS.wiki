Amazon ECR is a fully-managed Docker container registry. It is the so-called “AMAZON DOCKER HUB” of your containers!

To create a ECR repository:

**aws ecr create-repository --repository-name springbootrest-repository**

`
{
    "repository": {
        "repositoryArn": "arn:aws:ecr:eu-west-1:267737644774:repository/springbootrest-repository",
        "registryId": "267737644774",
        "repositoryName": "springbootrest-repository",
        "repositoryUri": "267737644774.dkr.ecr.eu-west-1.amazonaws.com/springbootrest-repository",
        "createdAt": "2020-08-22T17:58:37+02:00",
        "imageTagMutability": "MUTABLE",
        "imageScanningConfiguration": {
            "scanOnPush": false
        },
        "encryptionConfiguration": {
            "encryptionType": "AES256"
        }
    }
}
`