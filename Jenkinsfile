pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out code from GitHub...'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Checking Python application files...'

                bat 'python --version'
                bat 'python -m py_compile combine.py'
                bat 'python -m py_compile nutrition_engine.py'
                bat 'python -m py_compile train.py'
            }
        }

        stage('Test') {
            steps {
                echo 'Running basic Python validation...'

                bat 'python -m py_compile combine.py'
                bat 'python -m py_compile nutrition_engine.py'
                bat 'python -m py_compile train.py'
            }
        }

        stage('SAST - Static Code Analysis') {
            steps {
                echo 'Installing Bandit...'

                bat 'python -m pip install bandit'

                echo 'Scanning Python source code...'

                bat 'python -m bandit combine.py nutrition_engine.py train.py -f txt -o bandit-report.txt'
            }
        }

        stage('SCA - Dependency Vulnerability Scan') {
            steps {
                echo 'Creating dependency list...'

                writeFile file: 'requirements-ci.txt', text: '''pandas
numpy
scikit-learn
'''

                echo 'Installing pip-audit...'

                bat 'python -m pip install pip-audit'

                echo 'Checking dependencies for known vulnerabilities...'

                bat 'python -m pip_audit -r requirements-ci.txt -o pip-audit-report.txt'
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Building BiteWise Docker image...'

                bat 'docker build -t bitewise:latest .'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Starting BiteWise container...'

                bat 'docker rm -f bitewise 2>nul || exit /b 0'

                bat 'docker run -d --name bitewise -p 8000:8000 bitewise:latest'

                bat 'docker ps --filter "name=bitewise"'
            }
        }

        stage('DAST - Web Application Scan') {
            steps {
                echo 'Running OWASP ZAP Baseline Scan...'

                bat 'docker run --rm -v "%WORKSPACE%:/zap/wrk/:rw" ghcr.io/zaproxy/zaproxy:stable zap-baseline.py -t http://host.docker.internal:8000 -I -r zap-report.html'
            }
        }
    }

    post {
        always {
            echo 'Archiving security scan reports...'

            archiveArtifacts artifacts: 'bandit-report.txt,pip-audit-report.txt,zap-report.html', allowEmptyArchive: true

            echo 'Pipeline execution completed.'
        }

        success {
            echo '======================================'
            echo 'BITEWISE DEVSECOPS PIPELINE PASSED'
            echo '======================================'
        }

        failure {
            echo '======================================'
            echo 'BITEWISE PIPELINE FAILED'
            echo 'Check Console Output'
            echo '======================================'
        }
    }
}

