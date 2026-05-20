pipeline {
    agent any

    stages {

        stage('Clone Repository') {
            steps {
                git branch: 'dev',
                url: 'https://github.com/acemilyalcin/sample-node-project.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t sample-node-app .'
            }
        }

        stage('Run Docker Container') {
            steps {
                sh '''
                docker rm -f node-container || true
                docker run -d -p 3000:3000 --name node-container sample-node-app
                '''
            }
        }
    }
}
