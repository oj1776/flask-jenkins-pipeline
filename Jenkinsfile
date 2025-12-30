pipeline {
    agent any

    environment {
        VENV = "venv"
    }

    stages {

        stage('Clone Repository') {
            steps {
                echo 'Cloning GitHub repository'
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Installing dependencies'
                bat '''
                python -m venv %VENV%
                %VENV%\\Scripts\\pip install --upgrade pip
                %VENV%\\Scripts\\pip install -r requirements.txt
                '''
            }
        }

        stage('Run Unit Tests') {
            steps {
                echo 'Running unit tests'
                bat '''
                %VENV%\\Scripts\\pytest
                '''
            }
        }

        stage('Build Application') {
            steps {
                echo 'Building Flask application'
                bat 'echo Build successful'
            }
        }

        stage('Deploy Application') {
            steps {
                echo 'Deploying application'
                bat 'echo Application deployed successfully'
            }
        }
    }
}
