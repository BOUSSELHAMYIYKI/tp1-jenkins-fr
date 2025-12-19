pipeline {
  agent any
  stages {
    stage('Install') {
      steps {
        sh 'composer install --no-interaction --prefer-dist'
      }
    }
    stage('Test') {
      steps {
        sh 'composer test'
      }
    }
  }
}
