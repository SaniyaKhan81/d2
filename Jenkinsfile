pipeline {
    agent any
    environment {
        IMAGE_NAME = "sunny3991684/hw-java-app"
        CONTAINER_NAME = "hw-java-container"
    }
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Build') {
            steps {
                sh "docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} -t ${IMAGE_NAME}:latest ."
            }
        }
        stage('Automation Tests') {
            steps {
                sh """
                    OUTPUT=\$(docker run --rm ${IMAGE_NAME}:${BUILD_NUMBER})
                    echo "Program output: \$OUTPUT"
                    echo "\$OUTPUT" | grep -q "Hello, World - for jenkins- for example-333"
                """
            }
        }
        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push "${IMAGE_NAME}:${BUILD_NUMBER}"
                        docker push "${IMAGE_NAME}:latest"
                    '''
                }
            }
        }
        stage('Deploy') {
            steps {
                sh """
                    docker rm -f ${CONTAINER_NAME} 2>/dev/null || true
                    docker run -d --name ${CONTAINER_NAME} --restart unless-stopped ${IMAGE_NAME}:latest
                """
            }
        }
    }
}