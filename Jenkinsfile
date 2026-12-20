pipeline {
    agent any

    stages {
        stage('Checkout Source Code') {
            steps {
                echo 'Pulling code from Git repository...'
                checkout scm
            }
        }

        stage('Build & Execute Script') {
            steps {
                echo 'Running first.py...'
                bat '''
                    where py >nul 2>nul && py first.py || (
                        where python >nul 2>nul && python first.py || (
                            if exist "%LocalAppData%\\Programs\\Python\\Python313\\python.exe" (
                                "%LocalAppData%\\Programs\\Python\\Python313\\python.exe" first.py
                            ) else if exist "%LocalAppData%\\Programs\\Python\\Python312\\python.exe" (
                                "%LocalAppData%\\Programs\\Python\\Python312\\python.exe" first.py
                            ) else if exist "C:\\Python313\\python.exe" (
                                "C:\\Python313\\python.exe" first.py
                            ) else if exist "C:\\Program Files\\Python313\\python.exe" (
                                "C:\\Program Files\\Python313\\python.exe" first.py
                            ) else (
                                echo Python not found on Jenkins agent & exit /b 1
                            )
                        )
                    )
                '''
            }
        }

        stage('Code Stability Check') {
            steps {
                echo 'Verifying pipeline execution...'
                bat 'echo "Python script executed successfully!"'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: CI Pipeline completed successfully!'
        }
        failure {
            echo 'FAILURE: Pipeline failed. Check build logs.'
        }
    }
}
