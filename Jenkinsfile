
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code'
            }
        }

        stage('Build with Maven') {
            steps {
                bat 'mvn clean package'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t devops-demo:1.0 .'
            }
        }

        stage('Run Docker Container') {
            steps {
                bat 'docker run --rm devops-demo:1.0'
            }
        }
    }
}
