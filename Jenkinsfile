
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
    }
}
