pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 40, unit: 'MINUTES')
    }

    environment {
        IMAGE_TAG = "${BUILD_NUMBER}"
        PYTHON_EXE = 'C:\\Users\\Admin\\AppData\\Local\\Python\\pythoncore-3.15-64\\python.exe'
    }

    stages {

        // Stage 1: Checkout source code
        stage('Checkout') {
            steps {
                slackSend(
                    channel: 'C0D1QBX7Z9N',
                    color: '#439FE0',
                    message: "🚀 *STARTED:* InvoiceGuard Job `${env.JOB_NAME}` [#${env.BUILD_NUMBER}] has started.\n<${env.BUILD_URL}|View Build>"
                )

                checkout scm

                echo 'InvoiceGuard source code downloaded successfully'
            }
        }

        // Stage 2: Python Setup
        stage('Python Setup') {
            steps {
                powershell '''
                    if (!(Test-Path ".venv\\Scripts\\python.exe")) {
                        & $env:PYTHON_EXE -m venv .venv
                    }

                    & ".venv\\Scripts\\python.exe" -m pip install --upgrade pip
                    & ".venv\\Scripts\\python.exe" -m pip install -r backend\\requirements.txt

                    if ($LASTEXITCODE -ne 0) {
                        exit $LASTEXITCODE
                    }
                '''

                echo 'Python environment setup completed'
            }
        }

        // Stage 3: Backend Tests
        stage('Backend Tests') {
            steps {
                powershell '''
                    & ".venv\\Scripts\\python.exe" -m pytest -v --tb=short backend

                    if ($LASTEXITCODE -ne 0) {
                        exit $LASTEXITCODE
                    }
                '''

                echo 'Backend tests completed successfully'
            }
        }

        // Stage 4: Docker Build
        stage('Docker Build') {
            steps {
                powershell '''
                    docker version
                    if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }

                    docker build -t invoiceguard-backend:$env:IMAGE_TAG -t invoiceguard-backend:latest ./backend
                    if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }

                    docker build -t invoiceguard-frontend:$env:IMAGE_TAG -t invoiceguard-frontend:latest ./frontend
                    if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
                '''

                echo 'Docker images built successfully'
            }
        }

        // Stage 5: Verify Docker Images
        stage('Verify Docker Images') {
            steps {
                powershell '''
                    docker image inspect invoiceguard-backend:latest
                    if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }

                    docker image inspect invoiceguard-frontend:latest
                    if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }

                    docker images
                '''

                echo 'Docker images verified successfully'
            }
        }
    }

    post {

        // Successful Pipeline Notification
        success {
            slackSend(
                channel: 'C0D1QBX7Z9N',
                color: 'good',
                message: "✅ *SUCCESS:* InvoiceGuard Job `${env.JOB_NAME}` [#${env.BUILD_NUMBER}] completed successfully.\n\n*Backend Tests:* PASSED\n*Docker Images:* BUILT LOCALLY\n\n<${env.BUILD_URL}|View Build>"
            )
        }

        // Failed Pipeline Notification
        failure {
            slackSend(
                channel: 'C0D1QBX7Z9N',
                color: 'danger',
                message: "❌ *FAILURE:* InvoiceGuard Job `${env.JOB_NAME}` [#${env.BUILD_NUMBER}] failed.\n\nPlease check the Jenkins Console Output.\n\n<${env.BUILD_URL}console|View Console Logs>"
            )
        }

        // Unstable Pipeline Notification
        unstable {
            slackSend(
                channel: 'C0D1QBX7Z9N',
                color: 'warning',
                message: "⚠️ *UNSTABLE:* InvoiceGuard Job `${env.JOB_NAME}` [#${env.BUILD_NUMBER}] finished with an unstable status.\n\nCheck backend test results and build logs.\n\n<${env.BUILD_URL}|View Build>"
            )
        }

        always {
            echo 'InvoiceGuard pipeline execution finished.'
        }
    }
}
