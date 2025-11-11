pipeline {
    agent any

    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'main', url: 'https://github.com/Hamid-Ali11/jenkins.git'
            }
        }

        stage('Build') {
            steps {
                echo "Running the build stage..."
                sh "echo 'Hello from Jenkins Pipeline!'"
            }
        }

        stage('Test') {
            steps {
                echo "Running test Stage..."
                sh "echo 'All tests passed ✅'"
            }
        }
    }
}
