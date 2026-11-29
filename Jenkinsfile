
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

                        $DOCKER_PASS | docker login `
                            -u $DOCKER_USER `
                            --password-stdin

                        if ($LASTEXITCODE -ne 0) {
                            throw "Docker Hub login failed!"
                        }

                        Write-Host "Docker Hub login successful!"
                    '''
                }
            }
        }

    }
}
