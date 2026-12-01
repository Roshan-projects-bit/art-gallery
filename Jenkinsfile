
pipeline {
    agent {
        label 'docker'
    }

    triggers {
        pollSCM('* * * * *')
    }

    options {
        disableConcurrentBuilds()
    }

    environment {
        IMAGE_NAME = 'roshandockerdesktop/art-gallery'
        IMAGE_TAG = "${BUILD_NUMBER}"
        IMAGE = "${IMAGE_NAME}:${IMAGE_TAG}"
        LATEST_IMAGE = "${IMAGE_NAME}:latest"
    }

    stages {

        stage('Verify Agent') {
            steps {
                bat 'whoami'
                bat 'git --version'
                bat 'docker --version'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t %IMAGE% -t %LATEST_IMAGE% .'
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

                        $user = $env:DOCKER_USER.Trim()
                        $pass = $env:DOCKER_PASS.Trim()

                        if ($user -match '@') {
                            throw "Use your Docker Hub ID, not your email."
                        }

                        # Isolated Docker configuration
                        $env:DOCKER_CONFIG = Join-Path $env:WORKSPACE ".docker-config"

                        New-Item -ItemType Directory -Force `
                            -Path $env:DOCKER_CONFIG | Out-Null

                        Write-Host "Logging in to Docker Hub..."

                        $pass | docker login `
                            --username $user `
                            --password-stdin

                        if ($LASTEXITCODE -ne 0) {
                            throw "Docker Hub login failed!"
                        }

                        Write-Host "Docker Hub login successful!"

                        Write-Host "Pushing versioned image..."

                        docker push $env:IMAGE

                        if ($LASTEXITCODE -ne 0) {
                            throw "Versioned image push failed!"
                        }

                        Write-Host "Pushing latest image..."

                        docker push $env:LATEST_IMAGE

                        if ($LASTEXITCODE -ne 0) {
                            throw "Latest image push failed!"
                        }

                        Write-Host "Both images pushed successfully!"
                    '''
                }
            }
        }

        stage('Deploy Application') {
            steps {
                powershell '''
                    $ErrorActionPreference = "Stop"

                    $projectPath = "D:\\AWSnCloud\\totalrevisionArt-gallery\\art-gallery"

                    Set-Location $projectPath

                    # Set the new image version
                    $env:IMAGE_NAME = "roshandockerdesktop/art-gallery"
                    $env:IMAGE_TAG = $env:BUILD_NUMBER

                    # Detect currently deployed container
                    $containerId = docker compose ps -q web

                    if ($LASTEXITCODE -ne 0 -or -not $containerId) {
                        throw "No running web container found. Cannot perform rollback."
                    }

                    # Identify previous version
                    $previousImage = docker inspect `
                        --format '{{.Config.Image}}' $containerId

                    if ($LASTEXITCODE -ne 0 -or
                        $previousImage -notmatch '^roshandockerdesktop/art-gallery:(.+)$') {
                        throw "Could not identify previous image version."
                    }

                    $previousTag = $Matches[1]

                    Write-Host "Previous version: $previousTag"
                    Write-Host "New version: $env:IMAGE_TAG"

                    try {

                        # Pull new Docker image
                        Write-Host "Pulling new image..."

                        docker compose pull web

                        if ($LASTEXITCODE -ne 0) {
                            throw "New image pull failed!"
                        }

                        # Deploy new version
                        Write-Host "Deploying application..."

                        docker compose up -d web

                        if ($LASTEXITCODE -ne 0) {
                            throw "New deployment failed!"
                        }

                        # Application health check
                        Write-Host "Checking application health..."

                        $healthy = $false

                        for ($i = 1; $i -le 24; $i++) {

                            try {
                                $response = Invoke-WebRequest `
                                    -Uri "http://localhost:9000" `
                                    -TimeoutSec 5 `
                                    -UseBasicParsing `
                                    -ErrorAction Stop

                                if ($response.StatusCode -ge 200 -and
                                    $response.StatusCode -lt 400) {

                                    $healthy = $true

                                    Write-Host "Health check passed! HTTP $($response.StatusCode)"

                                    break
                                }
                            }
                            catch {
                                Write-Host "Health check attempt $i failed."
                            }

                            Start-Sleep -Seconds 5
                        }

                        if (-not $healthy) {
                            throw "New application failed health check!"
                        }

                        Write-Host "Deployment successful!"
                        Write-Host "Running version: $env:IMAGE_TAG"

                    }
                    catch {

                        $deploymentError = $_.Exception.Message

                        Write-Warning "Deployment failed: $deploymentError"

                        Write-Host "Starting automatic rollback..."

                        # Restore previous image
                        $env:IMAGE_TAG = $previousTag

                        Write-Host "Restoring version: $previousTag"

                        docker compose up -d web

                        if ($LASTEXITCODE -ne 0) {
                            throw "Automatic rollback failed!"
                        }

                        # Verify rollback
                        $rollbackHealthy = $false

                        Write-Host "Checking restored application..."

                        for ($i = 1; $i -le 36; $i++) {

                            try {
                                $response = Invoke-WebRequest `
                                    -Uri "http://localhost:9000" `
                                    -TimeoutSec 10 `
                                    -UseBasicParsing `
                                    -ErrorAction Stop

                                if ($response.StatusCode -ge 200 -and
                                    $response.StatusCode -lt 400) {

                                    $rollbackHealthy = $true

                                    Write-Host "Rollback health check passed! HTTP $($response.StatusCode)"

                                    break
                                }
                            }
                            catch {
                                Write-Host "Rollback attempt $i failed."
                            }

                            Start-Sleep -Seconds 5
                        }

                        if (-not $rollbackHealthy) {
                            throw "Rollback deployment is unhealthy!"
                        }

                        Write-Host "Rollback successful!"
                        Write-Host "Restored version: $previousTag"

                        throw "New deployment failed. Previous version restored successfully."
                    }
                '''
            }
        }
    }

    post {
        always {
            bat 'if exist .docker-config rmdir /s /q .docker-config'
        }
    }
}
