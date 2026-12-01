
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
                            throw "DOCKER_USER looks like an email. Use your Docker ID instead."
                        }

                        # Isolated Docker configuration
                        $env:DOCKER_CONFIG = Join-Path $env:WORKSPACE ".docker-config"
                        New-Item -ItemType Directory -Force -Path $env:DOCKER_CONFIG | Out-Null

                        # Write token to a temporary file with NO trailing newline
                        $tokenFile = Join-Path $env:WORKSPACE "token.tmp"
                        [System.IO.File]::WriteAllText($tokenFile, $pass)

                        Write-Host "Logging in to Docker Hub..."

                        cmd /c "docker login --username $user --password-stdin < `"$tokenFile`""

                        $loginExit = $LASTEXITCODE

                        Remove-Item $tokenFile -Force -ErrorAction SilentlyContinue

                        if ($loginExit -ne 0) {
                            throw "Docker Hub login failed!"
                        }

                        Write-Host "Login successful!"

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

                    # Set new image version
                    $env:IMAGE_NAME = "roshandockerdesktop/art-gallery"
                    $env:IMAGE_TAG = $env:BUILD_NUMBER

                    Write-Host "Checking existing deployment..."

                    # Include stopped containers as well
                    $containerId = docker compose ps -a -q web

                    if ($LASTEXITCODE -ne 0) {
                        throw "Could not check Docker Compose containers."
                    }

                    # Detect previous deployment
                    $previousTag = $null

                    if ($containerId) {

                        $previousImage = docker inspect `
                            --format '{{.Config.Image}}' $containerId

                        if ($LASTEXITCODE -ne 0) {
                            throw "Could not inspect previous web container."
                        }

                        if ($previousImage -match '^roshandockerdesktop/art-gallery:(.+)$') {
                            $previousTag = $Matches[1]
                            Write-Host "Previous version: $previousTag"
                        }
                        else {
                            throw "Could not identify previous image version."
                        }

                    }
                    else {
                        Write-Host "No previous web deployment found."
                        Write-Host "Starting first-time deployment..."
                    }

                    Write-Host "New version: $env:IMAGE_TAG"

                    try {

                        # Pull new image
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

                        # Health check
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
                            throw "New application version failed health check!"
                        }

                        Write-Host "Deployment successful!"
                        Write-Host "Running version: $env:IMAGE_TAG"

                    }
                    catch {

                        $deploymentError = $_.Exception.Message

                        Write-Warning "Deployment failed: $deploymentError"

                        # First deployment has no previous version
                        if (-not $previousTag) {
                            throw "First deployment failed. No previous version is available for rollback. Error: $deploymentError"
                        }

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

                                    Write-Host "Rollback health check passed!"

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
            bat 'if exist token.tmp del /f /q token.tmp'
        }
    }
}
