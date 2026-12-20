
pipeline {
    agent any

    stages {
        stage('GitHub Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/kumari-velpuri/Student-Management-System.git'
            }
        }

        stage('Build Backend') {
            steps {
                dir('Backend/spring-boot-app') {
                    sh 'MAVEN_OPTS="-Xms128m -Xmx384m" ./mvnw -B -DskipTests package'
                }
            }
        }

        stage('Build Frontend') {
            steps {
                dir('frontend') {
                    sh 'docker build -t student-frontend:latest .'
                }
            }
        }

        stage('Build Backend Docker Image') {
            steps {
                sh 'docker build -t student-backend:latest Backend/spring-boot-app'
            }
        }
    }

    post {
        success {
            echo 'Application build completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check the console logs.'
        }
    }
}
