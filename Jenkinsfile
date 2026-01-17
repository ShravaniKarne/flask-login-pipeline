pipeline {
    agent any

    stages {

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
                echo 'Flask Login Page Deployed Successfully'
            }
        }
    }
}
