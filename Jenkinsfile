pipeline {
   agent { label 'devops' }


   
   stages {
        stage('Helm Validation') {
            steps {
                sh 'helm lint ./devops-training '
                 sh ' helm template  training-ci ./devops-training -n devops-training '
                  
            }
        }
    }
     stages {
        stage('docker build') {
            steps {
                sh 'docker build -t  devops-training:ci .'
                
                  
            }
        }
    }
}