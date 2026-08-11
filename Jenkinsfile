pipeline {
    agent any

    environment {
        DEPLOY_DIR = 'C:\\inetpub\\wwwroot'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out code from GitHub...'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Build Step: Checking project files...'
                bat 'dir'
            }
        }

        stage('Test') {
            steps {
                echo 'Test Step: Validating HTML...'
                bat 'tidy -errors index.html'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying web application to IIS...'

                bat 'xcopy /Y /I index.html "%DEPLOY_DIR%\\"'
                bat 'xcopy /Y /I style.css "%DEPLOY_DIR%\\"'
                bat 'xcopy /Y /I script.js "%DEPLOY_DIR%\\"'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
            echo 'Visit: http://localhost/index.html'
        }

        failure {
            echo 'Pipeline failed. Check the console output.'
        }
    }
}