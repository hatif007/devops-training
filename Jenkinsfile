pipeline {
   agent { label 'devops' }


   
   stages {
        stage('Environment Validation') {
            steps {
                sh 'helm lint ./devops-training devops-training'
                 sh ' helm template --api-versions networking.k8s.io/v1,cert-manager.io/v1  training-ci ./devops-training '
                  
            }
        }
    }
}