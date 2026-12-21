pipeline {
    agent any
    environment {
        DOCKER_IMAGE = "haroldjenkins11/mi-app-devops"
    }
    stages {
        stage('1. Build (Docker)') {
            steps {
                sh "docker build -t ${DOCKER_IMAGE}:v${BUILD_NUMBER} ."
            }
        }
        stage('2. Push (Docker Hub)') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                    sh "echo \$PASS | docker login -u \$USER --password-stdin"
                    sh "docker push ${DOCKER_IMAGE}:v${BUILD_NUMBER}"
                }
            }
        }
        stage('3. Deploy (Kubernetes)') {
            steps {
                sh "kubectl set image deployment/mi-app-deployment mi-app=${DOCKER_IMAGE}:v${BUILD_NUMBER}"
            }
        }
    }
}
