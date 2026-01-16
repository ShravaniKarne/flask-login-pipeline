pipeline {
    agent any

    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'main',
                url: 'https://github.com/<YOUR-USERNAME>/flask-login-pipeline.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build --no-cache -t flask-login-app .'
            }
        }

        stage('Run Container') {
            steps {
                bat 'docker rm -f flask-login-container || exit 0'
                bat 'docker run -d -p 5001:5001 --name flask-login-container flask-login-app'
            }
        }

        stage('Success') {
            steps {
                echo 'Login Page Deployed Successfully'
            }
        }
    }
}
