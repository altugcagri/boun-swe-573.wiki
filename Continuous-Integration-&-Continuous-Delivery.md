## CircleCI

[CircleCI](https://circleci.com/docs/) is used for the continuous integration and continuous delivery. There are three pipeline integrations on the project. I created one pipeline for each branch on github. For the sonarcloud integration I used dev branch pipeline. For backend implementation I used backend-master branch pipeline. Finally, ı used the web-master branch for frontend pipeline.

### Backend Pipeline

For the back end pipeline there are three jobs on the workflow. In the first Job it runs the tests. If the test job gets results as success, second job starts. In the second job it runs build commands. It creates a jar file and puts it in a docker image. After that, it pushes the image to AWS repositories and starts a new container from pushed image on the AWS environment.

![Backend](https://github.com/altugcagri/boun-swe-573/blob/dev/images/BuildBackEnd.PNG)

### Frontend Pipeline

For the front end pipeline there are two jobs on the workflow. Because, I did  not write any unit test for font end. There is no need for test job. In the first job it runs build commands. It creates a build directory and puts it in a docker image. After that, it pushes the image to AWS repositories and starts a new container from pushed image on the AWS environment.

![Frontend](https://github.com/altugcagri/boun-swe-573/blob/dev/images/BuildFrontEnd.PNG)


### Full Report

![CircleCi](https://github.com/altugcagri/boun-swe-573/blob/dev/images/CircleCi.PNG)
