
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
        IMAGE_NAME = 'jenkins-website'
        CONTAINER_NAME = 'website-app'
        APP_PORT = '8080'
        TEST_PORT = '8082'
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
                    http://127.0.0.1:${TEST_PORT}/ \
                    -o test-response.html

                    grep -q "<h1>" test-response.html
                '''
            }

            post {
                always {
                    sh '''
                        docker logs website-test-${BUILD_NUMBER} || true

                        docker rm -f \
                        website-test-${BUILD_NUMBER} || true
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                echo '===== DEPLOY STAGE ====='

                sh '''
                    docker rm -f ${CONTAINER_NAME} || true

                    docker run -d \
                    --name ${CONTAINER_NAME} \
                    --restart unless-stopped \
                    -p ${APP_PORT}:80 \
                    ${IMAGE_NAME}:${BUILD_NUMBER}
                '''
            }
        }

        stage('Verify') {
            steps {
                echo '===== VERIFY STAGE ====='

                sh '''
                    curl --fail --silent --show-error \
                    --retry 10 --retry-all-errors \
                    --retry-delay 2 --max-time 5 \
                    http://127.0.0.1:${APP_PORT}/
                '''
            }
        }
    }

    post {
        success {
            echo 'Deployment Successful'
        }

        failure {
            echo 'Pipeline Failed'
        }
    }
}
