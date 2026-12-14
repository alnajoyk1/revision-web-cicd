
pipeline {
    agent any

    environment {
        DOCKER_USER = 'alnajoyk1'
        IMAGE_NAME = 'revision-web'
        DOCKER_PATH = 'C:\\Users\\Asus\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe'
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
                bat '''
                    "%DOCKER_PATH%" build -t %DOCKER_USER%/%IMAGE_NAME%:%BUILD_NUMBER% .
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USERNAME',
                    passwordVariable: 'DOCKER_PASSWORD'
                )]) {
                    bat '''
                        "%DOCKER_PATH%" login -u %DOCKER_USERNAME% -p %DOCKER_PASSWORD%
                        "%DOCKER_PATH%" push %DOCKER_USER%/%IMAGE_NAME%:%BUILD_NUMBER%
                        "%DOCKER_PATH%" logout
                    '''
                }
            }
        }
    }
}
