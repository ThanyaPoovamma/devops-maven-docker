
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
                bat '"C:\\Users\\thany\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" build -t devops-demo:1.0 .'
            }
        }

        stage('Run Docker Container') {
            steps {
                bat '"C:\\Users\\thany\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" run --rm devops-demo:1.0'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKERHUB_USER',
                    passwordVariable: 'DOCKERHUB_TOKEN'
                )]) {
                    bat '''
                        @echo off
                        echo %DOCKERHUB_TOKEN% | "C:\\Users\\thany\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" login --username "%DOCKERHUB_USER%" --password-stdin

                        "C:\\Users\\thany\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" tag devops-demo:1.0 thanya266/devops-demo:1.0

                        "C:\\Users\\thany\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" push thanya266/devops-demo:1.0

                        "C:\\Users\\thany\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" logout
                    '''
                }
            }
        }
    }
}
