pipeline {
    agent any

    triggers {
        // Check GitHub for new commits every minute
        pollSCM('* * * * *')
    }

    stages {
        stage('Build') {
            steps {
                echo 'Task: Compile and package the code'
                echo 'Tool: Maven'
            }
        }
        stage('Unit and Integration Tests') {
            steps {
                echo 'Task: Run unit tests to check the code works as expected'
                echo 'Task: Run integration tests to check the components work together'
                echo 'Tools: JUnit for unit tests, Selenium for integration tests'
            }
        }
        stage('Code Analysis') {
            steps {
                echo 'Task: Analyse the code to check it meets industry standards'
                echo 'Tool: SonarQube'
            }
        }
        stage('Security Scan') {
            steps {
                echo 'Task: Scan the code and its dependencies for known vulnerabilities'
                echo 'Tool: OWASP Dependency-Check'
            }
        }
        stage('Deploy to Staging') {
            steps {
                echo 'Task: Deploy the application to a staging server'
                echo 'Tool: AWS CodeDeploy to an AWS EC2 instance'
            }
        }
        stage('Integration Tests on Staging') {
            steps {
                echo 'Task: Run integration tests in the production-like staging environment'
                echo 'Tool: Postman with Newman'
            }
        }
        stage('Deploy to Production') {
            steps {
                echo 'Task: Deploy the application to the production server'
                echo 'Tool: AWS CodeDeploy to an AWS EC2 instance'
            }
        }
    }
}
