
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

        stage('Docker Hub Login') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-pat',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    bat '''
                        @echo off
                        echo Logging in to Docker Hub...

                        echo %DOCKER_PASS% | docker login --username "%DOCKER_USER%" --password-stdin

                        if errorlevel 1 (
                            echo Docker Hub authentication failed!
                            exit /b 1
                        )

                        echo Docker Hub login successful!
                    '''
                }
            }
        }


    }
}
