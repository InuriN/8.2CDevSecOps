pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/InuriN/8.2CDevSecOps.git',
                    credentialsId: 'github-credentials'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Run Tests') {
            steps {
                sh 'npm test || true'
            }
            post {
                always {
                    emailext(
                        subject: "Jenkins Build #${env.BUILD_NUMBER} - Run Tests: ${currentBuild.currentResult}",
                        body: """
Hello,

The Run Tests stage has completed.

Build Number : ${env.BUILD_NUMBER}
Stage Status : ${currentBuild.currentResult}
Build URL    : ${env.BUILD_URL}

Please check the attached log for details.

Regards,
Jenkins CI
                        """,
                        attachLog: true,
                        to: "inuri.au" + "@" + "gmail.com"
                    )
                }
            }
        }

        stage('Generate Coverage Report') {
            steps {
                sh 'npm run coverage || true'
            }
        }

        stage('NPM Audit (Security Scan)') {
            steps {
                sh 'npm audit || true'
            }
            post {
                always {
                    emailext(
                        subject: "Jenkins Build #${env.BUILD_NUMBER} - Security Scan: ${currentBuild.currentResult}",
                        body: """
Hello,

The NPM Audit Security Scan stage has completed.

Build Number : ${env.BUILD_NUMBER}
Stage Status : ${currentBuild.currentResult}
Build URL    : ${env.BUILD_URL}

Please check the attached log for full vulnerability details.

Regards,
Jenkins CI
                        """,
                        attachLog: true,
                        to: "inuri.au" + "@" + "gmail.com"
                    )
                }
            }
        }

    }
}
