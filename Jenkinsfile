pipeline {
environment { // Declaration of environment variables
DOCKER_ID = "benjaminfiche77" // replace this with your docker-id
DOCKER_IMAGE = "liora-api"
DOCKER_TAG = "v.${BUILD_ID}.0" // we will tag our images with the current build in order to increment the value by 1 with each new build
}
agent any // Jenkins will be able to select all available agents
stages {
  stage(' Docker Build'){ // docker build image stage
    steps {
      script {
      sh '''
        docker build -t $DOCKER_ID/$DOCKER_IMAGE:$DOCKER_TAG .
      '''
      }
    }
  }
  stage('Docker run'){ // run container from our builded image
    steps {
      script {
      sh '''
        docker run -d -p 80:80 --name jenkins $DOCKER_ID/$DOCKER_IMAGE:$DOCKER_TAG
        sleep 5
      '''
      }
    }
  }
  stage('Test Acceptance'){ // we launch the curl command to validate that the container responds to the request
    steps {
      script {
      sh '''
        curl localhost
        sleep 3
        docker rm -f jenkins
      '''
      }
    }
  }
  stage('Docker Push'){ //we pass the built image to our docker hub account
    environment
    {
      DOCKER_PASS = credentials("DOCKER_HUB_PASS") // we retrieve  docker password from secret text called docker_hub_pass saved on jenkins
    }
    steps {
      script {
        sh '''
            docker login -u $DOCKER_ID -p $DOCKER_PASS
            docker push $DOCKER_ID/$DOCKER_IMAGE:$DOCKER_TAG
        '''
      }
    }
  }
  stage('Deploy Dev'){
    environment {
    KUBECONFIG = credentials("Kub_Config") // we retrieve  kubeconfig from secret file called config saved on jenkins
    }
    steps {
      script {
    //   rm -Rf ~/.kube/
    //   mkdir ~/.kube/
    //   ls
    //   cat $KUBE_CONFIG > ~/.kube/config
    //   cp fastapi/values.yaml values.yml
    //   cat values.yml
    //   sed -i "s+tag.*+tag: ${DOCKER_TAG}+g" values.yml
    //   helm upgrade --install app fastapi --values=values.yml --namespace dev
      sh """
        rm -Rf ~/.kube/
        mkdir ~/.kube/
        cat $KUBECONFIG > ~/.kube/config
        cat ~/.kube/config
        sed -i 's+tag:.*+tag: \\"${DOCKER_TAG}\\"+g' fastapi/values.yaml
        helm upgrade --install app fastapi --namespace dev
      """
      }
    }
  }
  stage('Deploy Staging'){
    environment {
    KUBECONFIG = credentials("config") // we retrieve  kubeconfig from secret file called config saved on jenkins
    }
    steps {
      script {
            //   rm -Rf ~/.kube/
    //   mkdir ~/.kube/
    //   ls
    //   cat $KUBECONFIG > ~/.kube/config
    //   cp fastapi/values.yaml values.yml
    //   cat values.yml
    //   sed -i "s+tag.*+tag: ${DOCKER_TAG}+g" values.yml
    //   helm upgrade --install app fastapi --values=values.yml --namespace staging
        //export KUBECONFIG=KUBE_CONFIG
      sh """
        rm -Rf ~/.kube/
        mkdir ~/.kube/
        cat $KUBECONFIG > ~/.kube/config
        sed -i 's+tag:.*+tag: \\"${DOCKER_TAG}\\"+g' fastapi/values.yaml
        helm upgrade --install app fastapi --namespace staging
      """
      }
    }
  }
  stage('Deploy Prod'){
    environment {
      KUBECONFIG = credentials("config") // we retrieve  kubeconfig from secret file called config saved on jenkins
      }
      steps {
        // Create an Approval Button with a timeout of 15minutes.
        // this require a manuel validation in order to deploy on production environment
        timeout(time: 15, unit: "MINUTES") {
          input message: 'Do you want to deploy in production ?', ok: 'Yes'
        }
        script {
        //   rm -Rf ~/.kube/
        //   mkdir ~/.kube/
        //   ls
        //   cat $KUBE_CONFIG > ~/.kube/config
        //   cp fastapi/values.yaml values.yml
        //   cat values.yml
        //   sed -i "s+tag.*+tag: ${DOCKER_TAG}+g" values.yml
        //   helm upgrade --install app fastapi --values=values.yml --namespace prod
          sh """
            rm -Rf ~/.kube/
            mkdir ~/.kube/
            cat $KUBECONFIG > ~/.kube/config
            sed -i 's+tag:.*+tag: \\"${DOCKER_TAG}\\"+g' fastapi/values.yaml
            helm upgrade --install app fastapi --namespace prod
          """
        }
      }
    }
  }
}