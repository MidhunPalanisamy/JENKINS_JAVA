pipeline {
    agent any

    stages {
        stage('Compile') {
            steps {
                sh 'javac Code.java'
            }
        }

        stage('Run') {
            steps {
                sh 'java Code'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check errors above.'
        }
    }
}
