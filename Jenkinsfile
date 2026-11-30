pipeline {
  agent { label 'worker' }
  triggers { pollSCM('H/2 * * * *') }
  environment {
    IMAGE = "demo-site"
    CONTAINER = "demo-site"
  }
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Build image') {
      steps { sh 'docker build --build-arg BUILD_NUMBER=${BUILD_NUMBER} -t $IMAGE:latest .' }
    }
    stage('Deploy') {
      steps {
        sh '''
          docker rm -f $CONTAINER || true
          docker run -d --name $CONTAINER --restart unless-stopped -p 8081:80 $IMAGE:latest
        '''
      }
    }
    stage('Health check') {
      steps { sh 'sleep 3 && curl -f http://localhost:8081/' }
    }
  }
}
