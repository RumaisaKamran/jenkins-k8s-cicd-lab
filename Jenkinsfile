pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code from GitHub'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Compiling Java application'
                sh 'javac src/Main.java src/MainTest.java'
            }
        }

        stage('Test') {
            steps {
                echo 'Running automated tests'
                sh 'java -cp src MainTest'
            }
        }

        stage('Notify') {
            steps {
                echo 'CI/CD Pipeline completed successfully!'
            }
        }
    }
}
