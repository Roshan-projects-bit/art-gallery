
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
                    powershell '''
                        $env:DOCKER_TOKEN | docker login --username $env:DOCKER_USER --password-stdin

                        if ($LASTEXITCODE -ne 0) {
                            exit $LASTEXITCODE
                        }

                        Write-Host "Docker Hub login successful"

                        docker push roshandockerdesktop/art-gallery:1.0

                        if ($LASTEXITCODE -ne 0) {
                            exit $LASTEXITCODE
                        }
                    '''
                }
            }
        }

    }
}
