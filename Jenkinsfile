pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                url: 'YOUR_GITHUB_REPOSITORY_URL'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t netflix-clone .'
            }
        }

        stage('Deploy Application') {
            steps {
                sh '''
                docker stop netflix-container || true
                docker rm netflix-container || true

                docker run -d \
                --name netflix-container \
                -p 8080:80 \
                netflix-clone
                '''
            }
        }
    }
}
