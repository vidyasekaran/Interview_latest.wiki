cicd with aws codepipeline completed from in28minutes
( excerpts from Udemy section 13 of in28minutes course) 

For each microservices project has Pom.xml, dockerfile, appspec.yml and buildspec.yml which has container build instructions in dockerfile, ecs deploy instructions in appspec.yml and buildspec.yml.


https://www.udemy.com/course/deploy-spring-microservices-to-aws-with-ecs-and-aws-fargate/learn/lecture/15952738#overview

When code is checked in git we need to pull it and build docker image and store it in docker hub or aws ecr.it is private registry for us. 

1. We need to create a repository with project name as mutable (reusing same image meaning just latest image without versioning) or immutable ( with versions).

2. In aws console bring aws codepipeline create pipeline steps such as  source,build, deploy.

Source - Pickup the code from git or bit bucket etc.
Build - build docker container image and store it in aws ecr.
Deploy - pull docker image from aws ecr and deploy it in aws ecs service. In the project code we have 
appspec.yml which has Instructions to deploy in ecs @ Specific task definition which points to Url and container name. 


Pull the docker image and deploy it in aws ecs.