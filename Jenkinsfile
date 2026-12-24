
pipeline {

    agent none

    options {
        timestamps()
        disableConcurrentBuilds()
        skipDefaultCheckout(true)
    }

    environment {
        DOCKERHUB_USERNAME = 'sinan2004'
        DOCKERHUB_REPOSITORY = 'company-website'
        DOCKERHUB_CREDENTIAL_ID = 'DOCKERHUB_CREDENTIAL_ID'
        GITHUB_REPOSITORY_URL = 'https://github.com/sinan8191/company-website.git'

        IMAGE_NAME = "${DOCKERHUB_USERNAME}/${DOCKERHUB_REPOSITORY}"
        IMAGE_TAG = 'latest'
        CONTAINER_NAME = 'novatech-website'
    }

    stages {

        stage('Build and Push Docker Image') {

            agent {
                label 'build-server'
            }

            stages {

                stage('Checkout Source Code') {
                    steps {
                        git branch: 'main',
                            url: "${GITHUB_REPOSITORY_URL}"
                    }
                }

                stage('Build Docker Image') {
                    steps {
                        sh '''
                            docker build \
                                -t ${IMAGE_NAME}:${IMAGE_TAG} .
                        '''
                    }
                }

                stage('Login to Docker Hub') {
                    steps {
                        withCredentials([
                            usernamePassword(
                                credentialsId: "${DOCKERHUB_CREDENTIAL_ID}",
                                usernameVariable: 'DOCKER_USER',
                                passwordVariable: 'DOCKER_PASSWORD'
                            )
                        ]) {
                            sh '''
                                set +x

                                printf '%s' "$DOCKER_PASSWORD" |
                                docker login \
                                    --username "$DOCKER_USER" \
                                    --password-stdin
                            '''
                        }
                    }
                }

                stage('Push Docker Image') {
                    steps {
                        sh '''
                            docker push ${IMAGE_NAME}:${IMAGE_TAG}
                        '''
                    }
                }

                stage('Docker Logout') {
                    steps {
                        sh 'docker logout || true'
                    }
                }
            }

            post {
                always {
                    cleanWs()
                }
            }
        }

        stage('Deploy Application') {

            agent {
                label 'deploy-server'
            }

            steps {

                echo 'Starting deployment on deploy-server...'

                script {

                    withCredentials([
                        usernamePassword(
                            credentialsId: "${DOCKERHUB_CREDENTIAL_ID}",
                            usernameVariable: 'DOCKER_USER',
                            passwordVariable: 'DOCKER_PASSWORD'
                        )
                    ]) {

                        sh '''
                            set -eu
                            set +x

                            echo "Logging into Docker Hub..."

                            printf '%s' "$DOCKER_PASSWORD" |
                            docker login \
                                --username "$DOCKER_USER" \
                                --password-stdin

                            echo "Pulling latest Docker image..."

                            docker pull ${IMAGE_NAME}:${IMAGE_TAG}

                            echo "Stopping previous container..."

                            docker stop ${CONTAINER_NAME} || true

                            echo "Removing previous container..."

                            docker rm ${CONTAINER_NAME} || true

                            echo "Starting new application container..."

                            docker run -d \
                                --name ${CONTAINER_NAME} \
                                --restart unless-stopped \
                                -p 9090:80 \
                                ${IMAGE_NAME}:${IMAGE_TAG}

                            echo "Waiting for application startup..."

                            sleep 5

                            echo "Verifying deployment..."

                            if ! curl -fsS http://localhost:9090/ \
                                -o /dev/null; then

                                echo "Deployment verification failed."

                                docker logs ${CONTAINER_NAME}

                                docker rm -f ${CONTAINER_NAME} || true

                                exit 1
                            fi

                            echo "Application deployed successfully!"

                            docker logout
                        '''
                    }
                }
            }

            post {
                success {
                    echo 'Deployment completed successfully!'
                    echo 'Application URL: http://DEPLOYMENT-SERVER-IP:9090'
                }

                failure {
                    echo 'Deployment failed. Check Jenkins console output.'
                }
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed!'
        }
    }
}
