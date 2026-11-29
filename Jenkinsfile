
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
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    powershell '''
                        $ErrorActionPreference = "Stop"

                        Write-Host "Logging in to Docker Hub..."
                        Write-Host "Docker username: $env:DOCKER_USER"

                        $env:DOCKER_PASS | docker login `
                            --username $env:DOCKER_USER `
                            --password-stdin

                        if ($LASTEXITCODE -ne 0) {
                            throw "Docker Hub authentication failed. Check Jenkins credentials."
                        }

                        Write-Host "Docker Hub login successful!"
                    '''
                }
            }
        }

    }
}
