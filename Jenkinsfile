pipeline {
    agent any

    stages {
        stage('Clone Code') {
            steps {
                echo 'Code already cloned by Jenkins'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }
    }

    post {
        success {
            echo 'Build completed successfully!'
        }
    }
}
