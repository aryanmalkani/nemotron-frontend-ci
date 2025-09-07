pipeline {
  agent any

  environment {
    IMAGE_NAME     = "nemotron-frontend"
    CONTAINER_NAME = "nemotron-app"
    HOST_PORT      = "8086"   // preview app will run on http://localhost:8086
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
        sh 'echo "Workspace:" && pwd && echo && ls -la'
      }
    }

    stage('Build Docker Image (Node 22)') {
      steps {
        sh """
          docker build \
            -f Dockerfile.frontend \
            -t ${IMAGE_NAME}:${BUILD_NUMBER} \
            .
        """
      }
    }

    stage('Run Preview Container') {
      steps {
        sh """
          docker rm -f ${CONTAINER_NAME} || true
          docker run -d --name ${CONTAINER_NAME} -p ${HOST_PORT}:80 ${IMAGE_NAME}:${BUILD_NUMBER}
          sleep 3
          docker ps --filter "name=${CONTAINER_NAME}" --format "table {{.Names}}\\t{{.Status}}\\t{{.Ports}}"
        """
      }
    }
  }

  post {
    success {
      echo "✅ App running at: http://localhost:${HOST_PORT}"
    }
    always {
      sh 'docker images | head -n 20 || true'
      sh 'docker ps -a | head -n 20 || true'
    }
  }
}
