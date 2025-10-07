pipeline {
    agent any

    environment {
        DOCKER_DEV_IMAGE  = "myapp:dev"
        DOCKER_TEST_IMAGE = "myapp:test"
        DEV_PORT          = "8081"
        TEST_PORT         = "8082"
        DOCKERHUB_USER    = "your-dockerhub-username"
    }

    stages {

        stage('Checkout') {
            steps {
                echo "Checking out code..."
                git branch: 'main', url: 'https://github.com/punyagowda34/pipdoc.git'
            }
        }

        stage('Build Docker Images') {
            steps {
                echo "Building DEV Docker image..."
                bat "docker build -t %DOCKER_DEV_IMAGE% -f Dockerfile.dev ."

                echo "Building TEST Docker image..."
                bat "docker build -t %DOCKER_TEST_IMAGE% -f Dockerfile.test ."
            }
        }

        stage('Run Docker Containers') {
            steps {
                echo "Stopping old DEV container..."
                bat "docker rm -f dev-container || echo Dev container not found"

                echo "Running DEV container..."
                bat "docker run -d --name dev-container -p %DEV_PORT%:80 %DOCKER_DEV_IMAGE%"

                echo "Stopping old TEST container..."
                bat "docker rm -f test-container || echo Test container not found"

                echo "Running TEST container..."
                bat "docker run -d --name test-container -p %TEST_PORT%:80 %DOCKER_TEST_IMAGE%"
            }
        }

        stage('Push TEST Image to Docker Hub') {
            steps {
                echo "Logging into Docker Hub..."
                bat "echo %DOCKERHUB_PASSWORD% | docker login -u %DOCKERHUB_USER% --password-stdin"

                echo "Tagging TEST image..."
                bat "docker tag %DOCKER_TEST_IMAGE% %DOCKERHUB_USER%/myapp:test"

                echo "Pushing TEST image..."
                bat "docker push %DOCKERHUB_USER%/myapp:test"
            }
        }

        stage('Verify Deployment') {
            steps {
                echo "DEV container running at http://localhost:%DEV_PORT%"
                echo "TEST container running at http://localhost:%TEST_PORT%"
            }
        }
    }

    post {
        always {
            echo "Pipeline finished."
        }
        success {
            echo "Pipeline succeeded!"
        }
        failure {
            echo "Pipeline failed!"
        }
    }
}
