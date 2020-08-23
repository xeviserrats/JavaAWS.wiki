Amazon ECR is a fully-managed Docker container registry. It is the so-called “AMAZON DOCKER HUB” of your containers!

**Create a ECR repository**

```Shell
aws ecr create-repository --repository-name springbootrest-repository
```

```json
{
    "repository": {
        "repositoryArn": "arn:aws:ecr:eu-west-1:account_number:repository/springbootrest-repository",
        "registryId": "account_number",
        "repositoryName": "springbootrest-repository",
        "repositoryUri": "account_number.dkr.ecr.eu-west-1.amazonaws.com/springbootrest-repository",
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
```