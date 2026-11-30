pipeline {
    agent {
        label 'docker'
    }
    //implementation of trigger
    triggers {
    pollSCM('* * * * *')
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

                        # Safe diagnostics (secrets are masked, but lengths and brackets are not)
                        Write-Host "User: [$user]  (length $($user.Length))"
                        Write-Host "Token length: $($pass.Length)"
                        Write-Host "Token starts with dckr_pat_: $($pass.StartsWith('dckr_pat_'))"

                        if ($user -match '@') {
                            throw "DOCKER_USER looks like an email. Use your Docker ID instead."
                        }

                        # Use an isolated docker config so the Windows credential store
                        # and any stale login on the agent can't interfere
                        $env:DOCKER_CONFIG = Join-Path $env:WORKSPACE ".docker-config"
                        New-Item -ItemType Directory -Force -Path $env:DOCKER_CONFIG | Out-Null

                        # Write token to a temp file with NO trailing newline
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

                        Write-Host "Pushing Docker image..."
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

                        Write-Host "Both Docker images pushed successfully!"
                        Write-Host "Docker image pushed successfully!"
                    '''
                }
            }
        }

        stage('Deploy Application') {
            steps {
                powershell '''
                    $ErrorActionPreference = "Stop"

                    $projectPath = "D:\\AWSnCloud\\totalrevisionArt-gallery\\art-gallery"

                    Write-Host "Starting deployment..."

                    Set-Location $projectPath

                    Write-Host "Pulling latest Docker image..."

                    docker compose pull web

                    if ($LASTEXITCODE -ne 0) {
                        throw "Docker image pull failed!"
                    }

                    Write-Host "Deploying application..."

                    docker compose up -d

                    if ($LASTEXITCODE -ne 0) {
                        throw "Docker Compose deployment failed!"
                    }

                    Write-Host "Checking running containers..."

                    docker compose ps

                    if ($LASTEXITCODE -ne 0) {
                        throw "Container verification failed!"
                    }
                    Write-Host "Checking application health..."
                    $healthy = $false

                    for ($i = 1; $i -le 24; $i++) {
                        try {
                            $response = Invoke-WebRequest -Uri "http://localhost:9000" `
                                -TimeoutSec 5 -UseBasicParsing -ErrorAction Stop

                            if ($response.StatusCode -ge 200 -and $response.StatusCode -lt 400) {
                                $healthy = $true
                                break
                            }
                        } catch {
                            Write-Host "Health check attempt $i failed: $($_.Exception.Message)"
                        }

                        Start-Sleep -Seconds 5
                    }

                    if (-not $healthy) {
                        throw "Application health check failed at http://localhost:9000"
                    }

                    Write-Host "Application health check passed!"
                    Write-Host "Deployment completed successfully!"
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