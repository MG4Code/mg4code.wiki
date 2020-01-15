![](https://github.com/iMilad/mg4code/blob/master/CI-CD.PNG)

## AWS Elastic Beanstalk
https://aws.amazon.com/elasticbeanstalk/?nc1=h_ls

## Workflow
1. Elastic Beanstalk --> zip the package, upload manually
2. CodeBuild --> build the package, it will zip it and then we can upload it to step1


## CodeBuild
How to trigger:
* manually
* using Lambda function to trigger the build.
* third party continuous integration servers trigger CodeBuild
  * Using AWS CodePipeline to trigger a build as part of the management process.