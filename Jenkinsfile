pipeline {
    agent any

    tools {
        nodejs 'NodeJS-22'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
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

        stage('Docker Build') {
            steps {
                sh '''
                    docker build -t jesusquintana96/jenkins-demo-app:${BUILD_NUMBER} .
                    docker tag jesusquintana96/jenkins-demo-app:${BUILD_NUMBER} jesusquintana96/jenkins-demo-app:latest
                '''
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKERHUB_USERNAME',
                    passwordVariable: 'DOCKERHUB_TOKEN'
                )]) {
                    sh '''
                        echo "$DOCKERHUB_TOKEN" | docker login -u "$DOCKERHUB_USERNAME" --password-stdin
                        docker push jesusquintana96/jenkins-demo-app:${BUILD_NUMBER}
                        docker push jesusquintana96/jenkins-demo-app:latest
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                sh 'echo "Docker image successfully published!"'
            }
        }
    }
}
