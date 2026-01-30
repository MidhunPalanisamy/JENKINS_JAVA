pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                // Checkout your Git repository
                git url: 'https://github.com/MidhunPalanisamy/JENKINS_JAVA.git', branch: 'main'
            }
        }

        stage('Compile') {
            steps {
                // Compile the Java program
                sh 'javac code.java'
            }
        }

        stage('Run') {
            steps {
                // Run the compiled Java program
                sh 'java code'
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
