2022-06-23

## Intro
This readme is divided into two parts. The first part is about continuous integration (CI) in Gitlab and continuous deployment (CD) to AWS S3. The other part is about CI/CD pipelines to docker containers in AWS.
The pipelines and website will be created in Gitlab Web Ide. GIT will not be used.
This is a write-up from Youtube tutorial https://www.youtube.com/watch?v=PGyhBwLyK2U

## Requirements
- Validated Gitlab account
- AWS Free tier account

## Settings

Gitlab:
- In the Profile Account in the top right corner. Select preferences, click "Render whitespace characters in the Web IDE"

## First CI pipeline
Create new configuration file .gitlab-ci.yml file