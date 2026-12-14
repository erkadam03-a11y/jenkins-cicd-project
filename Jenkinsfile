pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t jenkins-cicd-app:${BUILD_NUMBER} .'
            }
        }

        stage('Test Docker Image') {
            steps {
                sh 'docker run --rm jenkins-cicd-app:${BUILD_NUMBER} sh -c "test -f /usr/share/nginx/html/index.html"'
            }
        }
    }
}