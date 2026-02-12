pipeline {
    agent {
        docker {
            image 'node:18'
        }
    }

    stages {
        stage('Build') {
            steps {
                sh 'node -v'
                sh 'npm install'
                sh 'npm start'
            }
        }
    }
}
