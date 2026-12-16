
pipeline {
    agent {
        label 'linux'
    }

    options {
        skipDefaultCheckout()
        disableConcurrentBuilds()
        timeout(time: 10, unit: 'MINUTES')
    }

    environment {
        IMAGE_NAME = 'samodd21/samod-test-1'
        TEST_PORT = '8082'
        IMAGE_TAG = "k8s-${BUILD_NUMBER}"
    }

    stages {

        stage('Checkout') {
            steps {
                echo '===== CHECKOUT STAGE ====='
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo '===== BUILD STAGE ====='

                sh '''
                    docker build \
                    -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                '''
            }
        }

        stage('Test') {
            steps {
                echo '===== TEST STAGE ====='

                sh '''
                    docker run -d \
                    --name website-test-${BUILD_NUMBER} \
                    -p 127.0.0.1:${TEST_PORT}:80 \
                    ${IMAGE_NAME}:${BUILD_NUMBER}

                    curl --fail --silent --show-error \
                    --retry 10 --retry-all-errors \
                    --retry-delay 2 --max-time 5 \
                    http://localhost:${TEST_PORT}
                '''
            }
            post {
                always {
                    sh '''
                        docker rm -f website-test-${BUILD_NUMBER} || true
                    '''
                }
            }
        }

        stage('Push') {
            steps {
                echo '===== PUSH STAGE ====='

                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x

                        export DOCKER_CONFIG=$(mktemp -d)
                        trap 'rm -rf "$DOCKER_CONFIG"' EXIT

                        echo "$DOCKER_TOKEN" | \
                        docker login -u "$DOCKER_USER" --password-stdin

                        docker push ${IMAGE_NAME}:${BUILD_NUMBER}

                        docker logout
                    '''
                }
            }
        }
        stage('Deploy') {
    steps {
        sh '''
            sed "s/:IMAGE_TAG/:${IMAGE_TAG}/g" \
                k8s/deployment.yaml | kubectl apply -f -

            kubectl apply -f k8s/service.yaml

            kubectl rollout status deployment/jenkins-website \
                -n jenkins-lab --timeout=120s
        '''
    }
}
    }

    post {
        success {
            echo 'Image successfully pushed to Docker Hub'
        }

        failure {
            echo 'Pipeline failed'
        }
    }
}
