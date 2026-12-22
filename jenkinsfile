
pipeline {
    agent any

    stages {
        stage('Clone Repository') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Mohammed-Zuwair/devops-cicd-project.git'
            }
        }

        stage('Validate Dockerfile') {
            steps {
                sh 'test -f Dockerfile'
                sh 'docker --version'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t devops-cicd-project:v1 .'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker tag devops-cicd-project:v1 "$DOCKER_USER/devops-cicd-project:v1"
                        docker push "$DOCKER_USER/devops-cicd-project:v1"
                        docker logout
                    '''
                }
            }
        }
    }
}
