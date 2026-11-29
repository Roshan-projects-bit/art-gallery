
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
        stage('Diagnose Docker Credentials') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    powershell '''
                        Write-Host "Checking Docker Hub credential binding..."

                        Write-Host "Username: $env:DOCKER_USER"
                        Write-Host "Token present: $([bool]$env:DOCKER_TOKEN)"
                        Write-Host "Token length: $($env:DOCKER_TOKEN.Length)"
                        Write-Host "Token starts with expected prefix: $($env:DOCKER_TOKEN.StartsWith('dckr_pat_'))"
                    '''
                }
            }
        }
    }
}
