[Amazon ECS](https://aws.amazon.com/ecs/) is a container orchestration service. It can be used with [Amazon ECR](https://aws.amazon.com/ecr/), a fully-managed Docker container registry . 

ECS and ECR will be used to deploy and example SpringBoot Application. 

The docker resources are placed in a public subnet. The [AWS resources](https://app.cloudcraft.co/view/f7e83475-90fd-4cab-93fc-fbd13eabe476?key=wRRa4fpSbwdX-jzWMMzxFw&interactive=true&embed=true) have been created with a [sample application](https://github.com/xeviserrats/JavaAWS) using JAVA SDK API v2.  

![](https://raw.githubusercontent.com/xeviserrats/JavaAWS/AWS_Docker_ECS/src/main/docs/Doc_AWS_000000056.png)

# Docker Image

We will pack a SpringRest Application in a Docker image. This repository has an [example application](https://github.com/xeviserrats/Java/tree/master/SpringBootRest) with a REST service. 

The WAR file has been uploaded to a Amazon S3 bucket.  The Dockerfile dowloads the WAR. In the last command, the WAR is started. 

Dockerfile:

```Dockerfile
FROM amazoncorretto:11
RUN  curl https://s3-eu-west-1.amazonaws.com/com.testaws.public/SprintBootRest/SpringBootRest-0.0.2-SNAPSHOT.war -o SpringBootRest-0.0.2-SNAPSHOT.war:0.0.2
CMD ["java","-jar","SpringBootRest-0.0.2-SNAPSHOT.war","--server.port=80"]
```

Create the Docker image:

```sh
docker build -t springbootrest .
```

We can check if the image has been created:
```sh
[ec2-user@ip-10-0-0-218 SpringBootRest]#   docker images | grep springbootrest
springbootrest                                                  latest              85b760510d25        4 minutes ago       470MB
```

# Create a ECR repository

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

## Push the image to ECR
```Shell
aws ecr get-login-password | docker login --username AWS --password-stdin  $ACCOUNT_OWNER.dkr.ecr.eu-west-1.amazonaws.com
docker tag 85b760510d25 $ACCOUNT_OWNER.dkr.ecr.eu-west-1.amazonaws.com/springbootrest-repository:0.0.4 
docker push --all-tags $ACCOUNT_OWNER.dkr.ecr.eu-west-1.amazonaws.com/springbootrest-repository
```

The Docker image is in the ECR repository:

![ECR Repository](https://raw.githubusercontent.com/xeviserrats/JavaAWS/AWS_Docker_ECS/src/main/docs/Doc_AWS_000000054.png)

# Configure ECS Cluster

This example use the subnets created using this [sample application](https://github.com/xeviserrats/JavaAWS). These subnet identifiers only exists in this AWS account. 


```
ecs-cli configure --cluster DockerRestCluster --default-launch-type FARGATE --region eu-west-1 --config-name   DockerRestConfig
ecs-cli up --cluster-config DockerRestConfig --subnets subnet-087619d18ceb89d6e,subnet-0fd955500630c4dc5 --vpc vpc-07c94d1e9db640ef6 --region eu-west-1
```

A new security group:

```
aws ec2 create-security-group --group-name DockerComposeSG --description "SecurityGroupDockerRequests" --vpc vpc-07c94d1e9db640ef6
{
    "GroupId": "sg-07fccdd7c2999a4b8"
}
aws ec2 authorize-security-group-ingress --group-id sg-07fccdd7c2999a4b8 --protocol tcp --port 80 --cidr 0.0.0.0/0 --region eu-west-1
```

**Docker Compose files:**

_docker-compose.yml_

```yml
version: '3'
services:
  web:
    image: account_number.dkr.ecr.eu-west-1.amazonaws.com/springbootrest-repository:0.0.4
    ports:
      - "80:80"
    logging:
      driver: awslogs
      options:
        awslogs-group: DockerRestCluster
        awslogs-region: eu-west-1
        awslogs-stream-prefix: web
```

_ecs-params.yml_

```yml
version: 1
task_definition:
  task_execution_role: ecsTaskExecutionRole
  ecs_network_mode: awsvpc
  task_size:
    mem_limit: 0.5GB
    cpu_limit: 256
run_params:
  network_configuration:
    awsvpc_configuration:
      subnets:
        - subnet-087619d18ceb89d6e
        - subnet-0fd955500630c4dc5
      security_groups:
        - sg-07fccdd7c2999a4b8
      assign_public_ip: ENABLED
```

Start the service (_compose service up_):

```Shell
ecs-cli compose --project-name SpringBootRest service up --create-log-groups --cluster-config DockerRestConfig --ecs-profile SpringBootProfile
```

The ECS service is created:

```
INFO[0000] Using ECS task definition                     TaskDefinition="SpringBootRest:2"
WARN[0000] Failed to create log group DockerRestCluster in eu-west-1: The specified log group already exists
INFO[0010] (service SpringBootRest) has started 1 tasks: (task 9dff27c7-b563-49f8-9000-c519245721b4).  timestamp="2020-08-23 09:25:39 +0000 UTC"
INFO[0040] Service status                                desiredCount=1 runningCount=1 serviceName=SpringBootRest
INFO[0040] ECS Service has reached a stable state        desiredCount=1 runningCount=1 serviceName=SpringBootRest
INFO[0040] Created an ECS service                        service=SpringBootRest taskDefinition="SpringBootRest:2"
```

The container is listening for requests at _54.229.138.251:80->80_

```
[ec2-user@ip-10-0-0-218 DockerRest]# ecs-cli compose --project-name SpringBootRest service ps --cluster-config DockerRestConfig --ecs-profile SpringBootProfile
Name                                      State    Ports                    TaskDefinition    Health
9dff27c7-b563-49f8-9000-c519245721b4/web  RUNNING  54.229.138.251:80->80/tcp  SpringBootRest:2  UNKNOWN
```

The AWS Console has the information about the ECS Task.

![](https://raw.githubusercontent.com/xeviserrats/JavaAWS/AWS_Docker_ECS/src/main/docs/Doc_AWS_000000004.png)


URL Rest Service: [http://54.229.138.251/Example/lastDigitOfPI](http://54.229.138.251/Example/lastDigitOfPI)

![Sample Call](https://raw.githubusercontent.com/xeviserrats/JavaAWS/AWS_Docker_ECS/src/main/docs/Doc_AWS_000000055.png)

It works. Seven is the past digit of PI ;·)
