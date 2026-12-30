<<<<<<< HEAD
pipeline{
  agents any
=======
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Setup Python') {
            steps {
                script {
                    if (isUnix()) {
                        sh '''
                            set -e
                            python3 -m venv .venv
                            .venv/bin/python -m pip install --upgrade pip

                            if [ -f requirements.txt ]; then
                                .venv/bin/python -m pip install -r requirements.txt
                            fi

                            if [ -f pyproject.toml ] || [ -f setup.py ]; then
                                .venv/bin/python -m pip install -e .
                            fi
                        '''
                    } else {
                        bat '''
                            @echo off
                            py -3 -m venv .venv || exit /b 1
                            .venv\\Scripts\\python.exe -m pip install --upgrade pip || exit /b 1
                            if exist requirements.txt .venv\\Scripts\\python.exe -m pip install -r requirements.txt || exit /b 1
                            if exist pyproject.toml .venv\\Scripts\\python.exe -m pip install -e . || exit /b 1
                            if not exist pyproject.toml if exist setup.py .venv\\Scripts\\python.exe -m pip install -e . || exit /b 1
                        '''
                    }
                }
            }
        }

        stage('Test') {
            steps {
                script {
                    if (isUnix()) {
                        sh '''
                            set -e
                            .venv/bin/python -m pip install pytest

                            if [ -d tests ] || [ -f pytest.ini ] || [ -f pyproject.toml ]; then
                                .venv/bin/python -m pytest
                            else
                                .venv/bin/python -m unittest discover -s . -p "test*.py"
                            fi
                        '''
                    } else {
                        bat '''
                            @echo off
                            .venv\\Scripts\\python.exe -m pip install pytest || exit /b 1
                            if exist tests (
                                .venv\\Scripts\\python.exe -m pytest
                            ) else if exist pytest.ini (
                                .venv\\Scripts\\python.exe -m pytest
                            ) else if exist pyproject.toml (
                                .venv\\Scripts\\python.exe -m pytest
                            ) else (
                                .venv\\Scripts\\python.exe -m unittest discover -s . -p "test*.py"
                            )
                            if errorlevel 1 exit /b 1
                        '''
                    }
                }
            }
        }

        stage('Build') {
            steps {
                script {
                    if (isUnix()) {
                        sh '.venv/bin/python -m compileall -q .'
                    } else {
                        bat '.venv\\Scripts\\python.exe -m compileall -q .'
                    }
                }
            }
        }
    }

    post {
        always {
            script {
                if (isUnix()) {
                    sh 'if [ -d .venv ]; then rm -rf .venv; fi'
                } else {
                    bat 'if exist .venv rmdir /s /q .venv'
                }
            }
        }
    }
>>>>>>> master
}
