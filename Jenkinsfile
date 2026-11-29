
pipeline {
    agent {
        label 'docker'
    }

    stages {
        stage('Verify Agent') {
            steps {
                bat 'whoami'
                bat 'git --version'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t roshandockerdesktop/art-gallery:1.0 .'
            }
        }
        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    bat '''
                    @echo off
                    echo Logging in to Docker Hub...
                    echo %DOCKER_TOKEN% | docker login -u "%DOCKER_USER%" --password-stdin
                    if errorlevel 1 exit /b 1

                    echo Pushing Docker image...
                    docker push roshandockerdesktop/art-gallery:1.0
                    if errorlevel 1 exit /b 1
                    '''
                }
            }
        }
    }
}
