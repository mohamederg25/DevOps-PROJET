
pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Unit Tests') {
            steps {
                dir('backend') {
                    sh 'mvn clean test'
                }
            }
        }

        stage('Build Spring Boot') {
            steps {
                dir('backend') {
                    sh 'mvn package -DskipTests'
                }
            }
        }

        stage('Docker Build & Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    dir('backend') {
                        sh '''
                            echo "$DOCKERHUB_TOKEN" | docker login \
                                -u "$DOCKERHUB_USER" --password-stdin

                            docker build \
                                -t "$DOCKERHUB_USER/devops-backend:$BUILD_NUMBER" \
                                -t "$DOCKERHUB_USER/devops-backend:latest" .

                            docker push "$DOCKERHUB_USER/devops-backend:$BUILD_NUMBER"
                            docker push "$DOCKERHUB_USER/devops-backend:latest"

                            docker logout
                        '''
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check the console output.'
        }
    }
}

