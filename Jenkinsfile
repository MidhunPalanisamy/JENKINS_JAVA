pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/MidhunPalanisamy/JENKINS_JAVA.git'
            }
        }

        stage('Build') {
            steps {
                sh 'javac code.java'
            }
        }

        stage('Execute') {
            steps {
                sh 'java code'
            }
        }
    }
}
