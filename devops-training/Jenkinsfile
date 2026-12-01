pipeline {
   agent { label 'devops' }


   
   stages {
        stage('Environment Validation') {
            steps {
                sh 'git --version'
                 sh 'helm version --short'
                  sh 'docker --version'
            }
        }
    }
}