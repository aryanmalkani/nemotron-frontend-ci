pipeline {
  agent any

  environment {
    IMAGE_NAME     = "nemotron-frontend"
    CONTAINER_NAME = "nemotron-app"
    HOST_PORT      = "8085"   // changed from 8081/8080
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm   // works if Jenkins is pulling your repo from GitHub
        sh 'echo "Workspace contents:" && ls -la'
      }
    }

    stage('Build Docker Image') {
      steps {
        script {
          sh """
            docker build \
              -f nemotron-frontend-main/Dockerfile.frontend \
              -t ${IMAGE_NAME}:${BUILD_NUMBER} \
              nemotron-frontend-main
          """
        }
      }
    }

    stage('Run Preview Container') {
      steps {
        script {
          sh """
            docker rm -f ${CONTAINER_NAME} || true
            docker run -d --name ${CONTAINER_NAME} -p ${HOST_PORT}:80 ${IMAGE_NAME}:${BUILD_NUMBER}
            sleep
