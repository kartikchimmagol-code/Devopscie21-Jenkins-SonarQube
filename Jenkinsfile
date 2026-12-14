pipeline {
    agent any

    tools {
        maven 'Maven-3.10'
    }

    stages {
        stage('SCM Synchronization') {
            steps {
                echo 'Fetching code from GitHub'
                checkout scm
            }
        }

        stage('Static Verification') {
            steps {
                sh 'mvn validate'
            }
        }

        stage('Compilation and Testing') {
            steps {
                sh 'mvn clean package'
            }
            post {
                always {
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube-Local') {
                    sh 'mvn sonar:sonar'
                }
            }
        }
    }
}
