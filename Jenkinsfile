pipeline {
    agent any
    environment {
        DOCKER_IMAGE = "haroldjenkins11/mi-app-devops"
    }
    stages {
        stage('1. Build (Docker)') {
            steps {
                sh "docker build -t \:v\ ."
            }
        }
        stage('2. Push (Docker Hub)') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                    sh "echo \ | docker login -u \ --password-stdin"
                    sh "docker push \:v\"
                }
            }
        }
        stage('3. Deploy (Kubernetes)') {
            steps {
                sh "kubectl set image deployment/mi-app-deployment mi-app=\:v\"
            }
        }
    }
}
