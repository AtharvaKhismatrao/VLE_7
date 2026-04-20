pipeline {
    agent any

    stages {
        stage('Clone') {
            steps {
                git 'https://github.com/AtharvaKhismatrao/VLE_7.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t myapp .'
            }
        }

        stage('Run Container') {
            steps {
                sh '''
                docker stop myapp || true
                docker rm myapp || true
                docker run -d -p 8081:80 --name myapp myapp
                '''
            }
        }
    }
}
