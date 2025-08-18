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
                sh 'python -m venv venv'
                sh '. venv/bin/activate && pip install -r requirements.txt'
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
                sh '. venv/bin/activate && python -m unittest discover'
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
