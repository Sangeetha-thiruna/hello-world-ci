pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/Sangeetha-thiruna/hello-world-ci.git'
            }
        }

        stage('Setup Python') {
            steps {
                echo 'Setting up Python environment...'
                bat """
                python -m venv venv
                call venv\\Scripts\\activate.bat
                pip install -r requirements.txt
                """
            }
        }

        stage('Build') {
            steps {
                echo 'Building project...'
                // Add build commands here if needed
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'
                bat """
                call venv\\Scripts\\activate.bat
                python -m unittest discover
                """
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying project...'
                // Add deploy commands here if you have a script
            }
        }
    }

    post {
        success {
            echo 'Pipeline is successful'
        }
        failure {
            echo 'Pipeline failed'
        }
    }
}