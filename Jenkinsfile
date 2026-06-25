pipeline {

    environment {
        PATH = "$PATH:/usr/bin/docker-compose"
    }

    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Build...'
                sh "ls -lisa"
            }
        }

        stage('Test') {
            steps {
                echo 'Running Test...'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Success...'
            }
        }

    }

}
