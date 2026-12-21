pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('BuildDockerImage') {
            steps {
                sh 'docker build -t single-server-cicd-website:latest .'
            }
        }

        stage('DeployContainer') {
            steps {
                sh '''
                docker rm -f website || true
                docker run -d --name website -p 80:80 single-server-cicd-website:latest
                '''
            }
        }

        stage('VerifyWebsite') {
            steps {
                sh '''
                sleep 5
                curl -f http://localhost
                '''
            }
        }
    }
}
