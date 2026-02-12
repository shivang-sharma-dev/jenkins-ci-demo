pipeline {
    agent any

    stages {
        stage('Clone') {
            steps {
                echo "Code cloned automatically by Jenkins"
            }
        }

        stage('Build') {
            steps {
                sh 'node -v'
                sh 'npm install'
                sh 'npm start'
            }
        }
    }
}
