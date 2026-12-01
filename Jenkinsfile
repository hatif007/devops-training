pipeline {
   agent { label 'devops' }
   triggers {
    pollSCM('H/5 * * * *')
}
environment {
       
       
        IMAGE_TAG  = "jenkins-${BUILD_ID}"
        GHCR_CREDS = credentials('github-ghcr')
         REGISTRY = 'ghcr.io'
       
        
    }

   
   stages {
        stage('Environment Validation') {
            steps {
                sh 'git --version'
                 sh 'helm version --short'
                  sh 'docker --version'
                  sh 'echo $GIT_BRANCH'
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
                
                 sh 'docker build -t devops-training:${IMAGE_TAG} .'
                 
}
        }
        stage('docker login') {
    when {
        environment name: 'GIT_BRANCH', value: 'origin/dev'
    }
    steps {
        sh 'printf "%s" "$GHCR_CREDS_PSW" | docker login "${REGISTRY}" -u "${GHCR_CREDS_USR}" --password-stdin'
    }
}

 stage('docker tag  ') {
    when {
        environment name: 'GIT_BRANCH', value: 'origin/dev'
    }
            steps {
                
      sh 'docker tag devops-training:$IMAGE_TAG $REGISTRY/hatif007/devops-training:$IMAGE_TAG'
}
                 
}
 stage('docker push  ') {
    when {
        environment name: 'GIT_BRANCH', value: 'origin/dev'
    }
            steps {
                
      sh 'docker image push $REGISTRY/hatif007/devops-training:$IMAGE_TAG'

}
                 
}
 
          
    }          
     post {
    always     { sh 'docker logout $REGISTRY'}

        }
   }


