pipeline {
    agent any

    environment {
        DOCKERHUB_USER = '23mis0192'
    }

    stages {

        stage('Build & Push V1') {
            steps {
                dir('v1') {
                    bat 'docker build -t %DOCKERHUB_USER%/shopping-app:v1 .'
                    bat 'docker push %DOCKERHUB_USER%/shopping-app:v1'
                }
            }
        }

        stage('Build & Push V2') {
            steps {
                dir('v2') {
                    bat 'docker build -t %DOCKERHUB_USER%/shopping-app:v2 .'
                    bat 'docker push %DOCKERHUB_USER%/shopping-app:v2'
                }
            }
        }

        stage('Build & Push V3') {
            steps {
                dir('v3') {
                    bat 'docker build -t %DOCKERHUB_USER%/shopping-app:v3 .'
                    bat 'docker push %DOCKERHUB_USER%/shopping-app:v3'
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                bat 'kubectl apply -f k8s/v1-deployment.yaml --validate=false --kubeconfig=C:\\Users\\Kiruthika\\.kube\\config'
                bat 'kubectl apply -f k8s/v2-deployment.yaml --validate=false --kubeconfig=C:\\Users\\Kiruthika\\.kube\\config'
                bat 'kubectl apply -f k8s/v3-deployment.yaml --validate=false --kubeconfig=C:\\Users\\Kiruthika\\.kube\\config'
                  }
        }
    }
}