pipeline {
    agent any
 
    stages {
 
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
            echo 'Pipeline completed successfully.'
        }
        failure {
            echo 'Pipeline failed. Please check logs.'
        }
    }
}
