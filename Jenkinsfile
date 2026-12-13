pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git url: 'https://github.com/jesus315450buckets/jenkins-demo-app.git', branch: 'main'
            }
        }

        stage('Build') {
            steps {
                sh 'echo "Building application..."'
                sh 'npm install'
            }
        }

        stage('Test') {
            steps {
                sh 'npm test'
            }
        }

        stage('Deploy') {
            steps {
                sh 'echo "Deployment stage completed!"'
            }
        }
    }
}
