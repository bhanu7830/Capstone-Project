pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
                echo 'GitHub code checked out successfully.'
            }
        }

        stage('Build') {
            steps {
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

        stage('SAST - Bandit') {
            steps {
                bat 'python -m pip install bandit'

                bat 'python -m bandit combine.py nutrition_engine.py train.py -f txt -o bandit-report.txt --exit-zero'
            }
        }

        stage('SCA - pip-audit') {
            steps {
                bat 'python -m pip install pip-audit'

                writeFile file: 'requirements-ci.txt',
                    text: 'pandas\nnumpy\nscikit-learn\n'

                bat 'python -m pip_audit -r requirements-ci.txt -f txt -o pip-audit-report.txt'
            }
        }

        stage('Docker Build') {
            steps {
                bat 'docker build -t bitewise:latest .'
            }
        }

        stage('DAST - OWASP ZAP') {
            steps {
                echo 'Starting DAST scan. Scan failure will not stop the complete pipeline.'

                catchError(buildResult: 'SUCCESS', stageResult: 'UNSTABLE') {
                    bat 'docker run --rm -v "%WORKSPACE%:/zap/wrk/:rw" ghcr.io/zaproxy/zaproxy:stable zap-baseline.py -t http://host.docker.internal:8000 -I -r zap-report.html'
                }
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'bandit-report.txt,pip-audit-report.txt,zap-report.html',
                allowEmptyArchive: true

            echo 'Pipeline execution completed.'
        }

        success {
            echo 'BITEWISE DEVSECOPS PIPELINE PASSED'
        }

        failure {
            echo 'PIPELINE FAILED - Check Console Output'
        }
    }
}
