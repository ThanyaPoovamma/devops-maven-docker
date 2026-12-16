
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
                bat '"C:\\Users\\thany\\Downloads\\apache-maven-3.10.3-bin\\apache-maven-3.10.3\\bin\\mvn.cmd" clean package'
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
