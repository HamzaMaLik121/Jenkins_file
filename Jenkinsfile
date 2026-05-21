@Library('my-library') _

pipeline {
    agent { label "agent" }
    stages {
        stage ("Code") {
            steps {
                git branch: 'main',
                    url: 'https://github.com/HamzaMaLik121/django-notes-app.git'
            }
        }
        stage ("Build") {
            steps {
                script {
                    dockerUtils.buildImage("notes-app")
                }
            }
        }
        stage ("Push") {
            steps {
                script {
                    dockerUtils.pushImage("notes-app", "dockerhub-creds")
                }
            }
        }
        stage ("Deploy") {
            steps {
                sh "docker compose up -d"
            }
        }
    }
}
