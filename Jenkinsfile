pipeline {
    agent any

    environment {
        // Docker image name
        IMAGE_NAME = "portfolio-angular"
        // Docker Compose project name (optional)
        COMPOSE_PROJECT = "portfilio"
        // Branch to build
        BRANCH = "main"
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: "${BRANCH}", url: 'https://github.com/Rayen123dev/portfelio.git', credentialsId: 'github-token'
            }
        }

        stage('Install Dependencies') {
            steps {
                dir('frontend') {
                    sh 'npm install'
                }
            }
        }

        stage('Build Angular') {
            steps {
                dir('frontend') {
                    sh 'npm run build -- --configuration production'
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                sh """
                docker build -t ${IMAGE_NAME} frontend/
                """
            }
        }

        stage('Deploy with Docker Compose') {
            steps {
                sh """
                docker compose -f docker-compose.yml down || true
                docker compose -f docker-compose.yml up -d --build
                """
            }
        }
    }

    post {
        success {
            echo '✅ Pipeline completed successfully!'
        }
        failure {
            echo '❌ Pipeline failed. Check logs!'
        }
    }
}
