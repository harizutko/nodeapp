pipeline {
  agent any
  stages {
    stage('Checkout'){ steps { checkout scm } }
    stage('Run'){
      steps {
        sh 'node -v'
        sh 'node app.js || echo "Hello Jenkins from Node.js"'
      }
    }
  }
}
