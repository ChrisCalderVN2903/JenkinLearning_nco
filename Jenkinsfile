pipeline {
  agent any
  stages {
    stage('Hello') {
      steps {
        sh '''
          echo "Hello from Jenkinsfile in VS Code!"
          mkdir -p out
          echo "Built at $(date)" > out/hello.txt
        '''
      }
    }
  }
  post {
    always {
      archiveArtifacts artifacts: 'out/**', allowEmptyArchive: true
    }
  }
}
