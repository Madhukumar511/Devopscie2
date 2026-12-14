pipeline {
    agent any

    environment {
        PATH = "C:\\Maven\\apache-maven-3.10.3\\bin;${env.PATH}"
    }

    stages {
        stage('Build') {
            steps {
                bat 'mvn clean compile'
            }
        }
        stage('Test') {
            steps {
                bat 'mvn test'
            }
        }
        stage('SonarQube Analysis') {
            steps {
                bat 'mvn sonar:sonar -Dsonar.projectKey=Devopscie2 -Dsonar.projectName=Devopscie2 -Dsonar.host.url=http://localhost:9000'
            }
        }
    }
}
