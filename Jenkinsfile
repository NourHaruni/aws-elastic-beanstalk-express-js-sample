pipeline {
    agent {
        docker {
            image 'node:16'
            args '-u root:root'
        }
    }
    stages {
        stage('Build') {
            steps {
                sh 'npm install --save'
            }
        }
    }
}
