pipeline {
    agent {
        label 'docker'
    }

    stages {
        stage('Verify Jenkins Agent') {
            steps {
                bat 'whoami'
                bat 'git --version'
                bat 'git status --short --branch'
            }
        }
    }
}