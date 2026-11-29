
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

        stage('Login and Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-pat',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    powershell '''
                        $ErrorActionPreference = "Stop"

                        Write-Host "Logging in to Docker Hub..."

                        $env:DOCKER_PASS | docker login `
                            --username $env:DOCKER_USER `
                            --password-stdin

                        if ($LASTEXITCODE -ne 0) {
                            throw "Docker Hub login failed!"
                        }

                        Write-Host "Login successful!"
                        Write-Host "Pushing Docker image..."

                        docker push roshandockerdesktop/art-gallery:1.0

                        if ($LASTEXITCODE -ne 0) {
                            throw "Docker image push failed!"
                        }

                        Write-Host "Docker image pushed successfully!"
                    '''
                }
            }
        }

    }
}
