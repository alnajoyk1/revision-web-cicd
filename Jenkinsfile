pipeline {
    agent any

    environment {
        DOCKER_USER = 'alnajoyk1'
        IMAGE_NAME = 'revision-web'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/alnajoyk1/revision-web-cicd.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t $DOCKER_USER/$IMAGE_NAME:$BUILD_NUMBER .
                '''
            }
        }
    }
}
