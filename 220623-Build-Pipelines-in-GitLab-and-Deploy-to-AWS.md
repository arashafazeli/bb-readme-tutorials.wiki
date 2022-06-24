2022-06-23

## Intro
This readme is divided into three parts. The first part is about continuous integration (CI) in Gitlab. The second is about deployment to AWS S3. The third part is about deployment to docker containers in AWS.
The pipelines and website will be created in Gitlab Web Ide. GIT is not used.

This is a write-up from Youtube tutorial https://www.youtube.com/watch?v=PGyhBwLyK2U

## Requirements
- Validated GitLab account
- AWS Free tier account


## Preparations

GitLab:
- Clone repository https://gitlab.com/kjebo/labb.git
- Create a new blank project in GitLab
- In the Profile Account in the top right corner. Select preferences, click "Render whitespace characters in the Web IDE"
- It is not possible to commit changes directly to the main branch. To protect the main, only merge requests are approved.
- In the new project Click Settings, Repository, expand Protected branches. In Allowed to push menu Select "no one"
- Click General, expand Merge requests. 
    - Merge method: Fast-forward merge
    - Squash commits when merging: Encourage
    - Merge checks: Pipelines must succeed




## The YML file
About Job artifacts and variables in yml
- Create new .gitlab-ci.yml file and copy the YML-code.

###    
    stages:
        - build
        - test

    variables:
        FILE_NAME: hello.txt

    build job:
        image: alpine
        stage: build
        script:
            - mkdir build
            - echo "Hello World" >> build/$FILE_NAME
            
        artifacts: 
            paths: 
                - build

    test job:
        image: alpine
        stage: test
        script: 
            - grep "Hello" build/$FILE_NAME

- Comment out "artifacts" in the build job. 
- Merge the job. The pipeline will start automatically.
- The test job will fail. Remove then the hashtags and commit the changes.
- Click browse in the Job artifacts menu on the right hand side to se the output. You can access it from the job log for the build stage

![Screenshot from 2022-06-24 10-34-23](https://user-images.githubusercontent.com/91129160/175504429-b4f3bdc5-5a9e-4390-b10f-23e38f6a654e.png)

Global variables can be defined and used as above. To access a the output from a specific stage, use job artifacts.


## Continuous Integration in GitLab
- Create new .gitlab-ci.yml file and copy the YML-code.
- To create a Node.js website, node docker image is used.
- The pipelines run after each change in any file.
- The website is built and tested by the pipeline, inside the docker container.

# 
    stages:
        - build
        - test

    build website:
        image: node:16-alpine
        stage: build
        script:
            - yarn install
            - yarn lint
            - yarn test
            - yarn build
        artifacts:
            paths:
                - build

    test website:
        image: node:16-alpine
        stage: test
        script:
            - yarn global add serve
            - apk add curl
            - serve -s build &
            - sleep 10
            - curl http://localhost:3000 | grep "React App"

## Continuous Deployment (AWS S3 Simple Storage Service)
Setting in AWS
- In the search box on the AWS console. Search on s3
    - Click Create bucket.
    - Enter Bucket name (must be unique) and AWS Region.
    - Click the Click Create bucket at the bottom

-Search on IAM
    - Add user: gitlab. Select AccessKey: Programmic access
    - Next
    - Add existing policies: AmazonS3FullAccess , AdministratorAccess-AWSElasticBeanstalk
    - Copy Access key ID and Secret access key to clipboard

Settings in Gitlab
- Click settings, CI/CD, expand  Variables, add new variable. Create:
    - AWS_S3_BUCKET The value is the name on AWS S3 bucket.
    - AWS_ACCESS_KEY_ID Access key ID from AWS IAM
    - AWS_DEFAULT_REGION Bucket AWS Region
    - AWS_SECRET_ACCESS_KEY Secret access key from AWS IAM (choose "masked variable" flag) 
    - GITLAB_DEPLOY_TOKEN
- Uncheck protect variable (It is only used in protected branches)

- Create new .gitlab-ci.yml file and copy the YML-code.
#
    stages:
        - build
        - package
        - test
        - deploy

    variables:
        APP_VERSION: $CI_PIPELINE_IID

    .build website:
        image: node:16-alpine
        stage: build
        script:
            - yarn install
            - yarn lint
            - yarn test
            - yarn build
            - echo $APP_VERSION > build/version.html
        artifacts:
            paths:
                - build

    .build docker image:
        stage: package
        image: docker:20.10.12
        services:
            - docker:20.10.12-dind
        script:
            - echo $CI_REGISTRY_PASSWORD | docker login -u $CI_REGISTRY_USER $CI_REGISTRY --password-stdin
            - docker build -t $CI_REGISTRY_IMAGE -t $CI_REGISTRY_IMAGE:$APP_VERSION .
            - docker image ls
            - docker push --all-tags $CI_REGISTRY_IMAGE

    .test docker image:
        stage: test
        image: curlimages/curl
        services:
            - name: $CI_REGISTRY_IMAGE:$APP_VERSION
              alias: website
        script:
            - curl http://website/version.html | grep $APP_VERSION

    deploy to production:
        image:
            name: amazon/aws-cli:2.4.11
            entrypoint: [""]
        stage: deploy
        variables:
            APP_NAME: My website
            APP_ENV_NAME: Mywebsite-env
        environment: production
        script:
            - aws --version
            - yum install -y gettext
            - export DEPLOY_TOKEN=$(echo $GITLAB_DEPLOY_TOKEN | tr -d "\n" | base64)
            - envsubst < templates/Dockerrun.aws.json > Dockerrun.aws.json
            - envsubst < templates/auth.json > auth.json
            - cat Dockerrun.aws.json
            - cat auth.json
            - aws s3 cp Dockerrun.aws.json s3://$AWS_S3_BUCKET/Dockerrun.aws.json
            - aws s3 cp auth.json s3://$AWS_S3_BUCKET/auth.json




