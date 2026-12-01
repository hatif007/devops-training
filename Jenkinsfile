pipeline {
   agent { label 'devops' }
environment {
       
       
        IMAGE_TAG  = "jenkins- ${BUILD_ID}"
       
        
    }

   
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
                
                 sh 'docker build -t  devops-training:${IMAGE_TAG} .'
                 
}
        }
   }
}