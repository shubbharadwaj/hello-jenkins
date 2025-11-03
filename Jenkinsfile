agent any
  stages {
    stage('Build') {
      steps {
        echo '--- BUILD: compiling... ---'
        sh 'echo build-step > build_output.txt'
      }
    }
    stage('Test') {
      steps {
        echo '--- TEST: running tests... ---'
        sh 'test -f build_output.txt && echo "tests passed" || (echo "tests failed"; exit 1)'
      }
    }
    stage('Deploy') {
      steps {
        echo '--- DEPLOY: pretend deploy ---'
        sh 'echo "deployed at $(date)" >> build_output.txt'
        sh 'cat build_output.txt'
      }
    }
  }
  post {
    always {
      echo "Pipeline finished. Status: ${currentBuild.currentResult}"
    }
  }
}
