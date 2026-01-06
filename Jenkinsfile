pipeline {
  agent any

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Build Docker Image') {
      steps {
        sh 'docker build -t nginx-app .'
      }
    }

    stage('Deploy') {
      steps {
        script {
          if (env.BRANCH_NAME == 'develop') {
            sh 'docker-compose -f docker/docker-compose-dev.yml up -d'
          }
          else if (env.BRANCH_NAME.startsWith("release/")) {
            sh 'docker-compose -f docker/docker-compose-qa.yml up -d'
          }
          else if (env.BRANCH_NAME.startsWith("hotfix/")) {
            sh 'docker-compose -f docker/docker-compose-uat.yml up -d'
          }
        }
      }
    }
  }
}
