pipeline {

    agent any
 
    stages {
 
        stage('Clone Code') {

            steps {

                echo 'Cloning source code...'

                git 'https://github.com/TestaccountPatankar/Jenkins-demo.git'

            }

        }
 
        stage('Build') {

            steps {

                echo 'Running build script...'

                sh 'chmod +x hello.sh'

                sh './hello.sh'

            }

        }
 
        stage('Archive Output') {

            steps {

                echo 'Archiving build artifacts...'

                archiveArtifacts artifacts: '**/*.sh', fingerprint: true

            }

        }

    }
 
    post {

        success {

            echo 'Pipeline completed successfully!'

        }

        failure {

            echo 'Pipeline failed. Please check logs.'

        }

        always {

            echo 'Pipeline execution finished.'

        }

    }

}

 
