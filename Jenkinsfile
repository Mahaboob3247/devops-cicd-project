pipeline {
  agent any
  environment {
    IMAGE_TAG = "cicd-nginx:${BUILD_NUMBER}"
    CONTAINER_NAME = "cicd-nginx"
  }
  options {
    timestamps()
    ansiColor('xterm')
  }
  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }
    stage('Build Docker Image') {
      steps {
        sh 'docker build -t $IMAGE_TAG .'
      }
    }
    stage('Stop Previous Container') {
      steps {
        sh 'docker rm -f $CONTAINER_NAME || true'
      }
    }
    stage('Run New Container') {
      steps {
        sh 'docker run -d --name $CONTAINER_NAME -p 80:80 --restart unless-stopped $IMAGE_TAG'
      }
    }
    stage('Health Check') {
      steps {
        sh 'sleep 2 && curl -f http://localhost || (docker logs $CONTAINER_NAME && exit 1)'
      }
    }
  }
  post {
    success {
      echo "Deployment successful ✅"
    }
    failure {
      echo "Deployment failed ❌"
    }
  }
}
