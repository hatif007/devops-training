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
         stage('helm Validation') {
            steps {
                sh 'helm lint ./devops-training '
                 sh 'helm template  training-ci ./devops-training -n devops-training'
                 
            }
        }
        stage('docker build ') {
            steps {
                sh 'docker build'
                 sh 'docker build -t  devops-training:ci .'
                 
            }
        }
    }
}