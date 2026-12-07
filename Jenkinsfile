
pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    stages {

        // 1. Get source code from GitHub
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        // 2. Execute unit tests
        stage('Unit Tests') {
            steps {
                dir('backend') {
                    sh 'mvn clean test'
                }
            }
        }

        // 3. Analyze code with SonarQube
        stage('SonarQube Analysis') {
            steps {
                dir('backend') {
                    withSonarQubeEnv('SonarQube') {
                        sh '''
                            mvn sonar:sonar \
                                -Dsonar.projectKey=DevOps-AppGestionDesProjets
                        '''
                    }
                }
            }
        }

        // 4. Check SonarQube Quality Gate
        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    script {
                        def qualityGate = waitForQualityGate()
                        if (qualityGate.status != 'OK') {
                            error "Quality Gate failed: ${qualityGate.status}"
                        }
                    }
                }
            }
        }

        // 5. Package Spring Boot application
        stage('Build Spring Boot') {
            steps {
                dir('backend') {
                    sh 'mvn package -DskipTests'
                }
            }
        }

        // 6. Build and push Docker image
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
