
pipeline {
    agent any

    environment {
        PYTHON = 'C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe'

        DOCKER_PATH = 'C:\\Users\\STUDENT\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin'

        PATH = "${DOCKER_PATH};${env.PATH}"

        IMAGE_NAME = 'my-python-app'

        DOCKERHUB_USER = 'aishu01926'
    }

    stages {

        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Application Build') {
            steps {
                bat '"%PYTHON%" -m py_compile app.py'
                echo 'Application build successful!'
            }
        }

        stage('Check Docker') {
            steps {
                bat 'where docker'
                bat 'docker --version'
                bat 'docker info'
            }
        }

        stage('Build and Tag Docker Image') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhublogin',
                    usernameVariable: 'DH_USER',
                    passwordVariable: 'DH_TOKEN'
                )]) {
                    bat 'docker build -t %DH_USER%/%IMAGE_NAME%:%BUILD_NUMBER% .'

                    bat 'docker tag %DH_USER%/%IMAGE_NAME%:%BUILD_NUMBER% %DH_USER%/%IMAGE_NAME%:latest'
                }
            }
        }

        stage('Push Image to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhublogin',
                    usernameVariable: 'DH_USER',
                    passwordVariable: 'DH_TOKEN'
                )]) {
                    bat 'echo %DH_TOKEN%| docker login -u %DH_USER% --password-stdin'

                    bat 'docker push %DH_USER%/%IMAGE_NAME%:%BUILD_NUMBER%'

                    bat 'docker push %DH_USER%/%IMAGE_NAME%:latest'

                    bat 'docker logout'
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Docker image built, tagged and pushed to Docker Hub!'
        }

        failure {
            echo 'FAILED: Check Console Output.'
        }
    }
}
