pipeline {
    agent any

    environment {
        APP_NAME = "simple-java-cicd-app"
        DOCKERHUB_USER = "YOUR_DOCKERHUB_USERNAME"
        IMAGE_TAG = "${BUILD_NUMBER}"
        DOCKER_IMAGE = "${DOCKERHUB_USER}/${APP_NAME}:${IMAGE_TAG}"
        DOCKER_IMAGE_LATEST = "${DOCKERHUB_USER}/${APP_NAME}:latest"
        DOCKER_CREDENTIALS_ID = "dockerhub-cred"
    }

    tools {
        jdk 'jdk17'
        maven 'maven3'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/AnandThiru-5566/Spring__boot.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Build Docker') {
            steps {
                sh 'docker build -t $DOCKER_IMAGE -t $DOCKER_IMAGE_LATEST .'
            }
        }

        stage('Push Docker') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: "${DOCKER_CREDENTIALS_ID}",
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push $DOCKER_IMAGE
                        docker push $DOCKER_IMAGE_LATEST
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    sed -i "s|YOUR_DOCKERHUB_USERNAME/simple-java-cicd-app:latest|$DOCKER_IMAGE|g" k8s/deployment.yaml
                    kubectl apply -f k8s/deployment.yaml
                    kubectl apply -f k8s/service.yaml
                '''
            }
        }
    }
}