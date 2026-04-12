pipeline {
    agent any

    environment {
        DOCKERHUB_USER = '23mis0192'
    }

    stages {

        stage('Build & Push V1') {
    steps {
        dir('v1') {
            bat 'docker build --no-cache -t %DOCKERHUB_USER%/shopping-app:v1 .'
            bat 'docker push %DOCKERHUB_USER%/shopping-app:v1'
        }
    }
}

stage('Build & Push V2') {
    steps {
        dir('v2') {
            bat 'docker build --no-cache -t %DOCKERHUB_USER%/shopping-app:v2 .'
            bat 'docker push %DOCKERHUB_USER%/shopping-app:v2'
        }
    }
}

stage('Build & Push V3') {
    steps {
        dir('v3') {
            bat 'docker build --no-cache -t %DOCKERHUB_USER%/shopping-app:v3 .'
            bat 'docker push %DOCKERHUB_USER%/shopping-app:v3'
        }
    }
}
    }
}