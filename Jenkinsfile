pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/harshini-m-devops/jenkins-demo-0.git'
            }
        }

        stage('Build') {
            steps {
                sh 'chmod +x script.sh'
                sh './script.sh'
            }
        }
    }

    post {
        always {
            emailext (
                subject: "Build Status: ${currentBuild.currentResult}",
                body: """ 
Job Name: ${env.JOB_NAME}
Build Number: ${env.BUILD_NUMBER}
Build Status: ${currentBuild.currentResult}
Build URL: ${env.BUILD_URL}
                """,
                to: "harimar007@gmail.com"
            )
        }
    }
}

