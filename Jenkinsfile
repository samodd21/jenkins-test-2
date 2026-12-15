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
        failure {
            sh '''
                docker logs website-test-${BUILD_NUMBER} || true
            '''
        }

        always {
            sh '''
                docker rm -f website-test-${BUILD_NUMBER} || true
            '''
        }
    }
}
