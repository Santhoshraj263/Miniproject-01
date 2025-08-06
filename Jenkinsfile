pipeline {
  agent any

  environment {
    DOCKER_IMAGE = "santhoshraj263/miniproject"
    DOCKER_TAG = "latest"
    DOCKER_CREDENTIALS_ID = "dockerhub-creds"
    KUBECONFIG_CREDENTIALS_ID = "kubeconfig-creds"
  }

  stages {
    stage('Checkout') {
      steps {
        git url: 'https://github.com/Santhoshraj263/Miniproject-01.git', branch: 'main'
      }
    }

    stage('Build Docker Image') {
      steps {
        script {
          docker.build("${DOCKER_IMAGE}:${DOCKER_TAG}")
        }
      }
    }

    stage('Push to DockerHub') {
      steps {
        withCredentials([usernamePassword(credentialsId: "${DOCKER_CREDENTIALS_ID}", usernameVariable: 'USERNAME', passwordVariable: 'PASSWORD')]) {
          script {
            docker.withRegistry('https://index.docker.io/v1/', "${DOCKER_CREDENTIALS_ID}") {
              docker.image("${DOCKER_IMAGE}:${DOCKER_TAG}").push()
            }
          }
        }
      }
    }

    stage('Deploy to Kubernetes') {
      steps {
        withCredentials([file(credentialsId: "${KUBECONFIG_CREDENTIALS_ID}", variable: 'KUBECONFIG')]) {
          sh '''
            export KUBECONFIG=$KUBECONFIG
            kubectl apply -f k8s/deployment.yaml
            kubectl apply -f k8s/service.yaml
          '''
        }
      }
    }
  }
}
