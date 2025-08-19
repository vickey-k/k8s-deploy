pipeline {
    agent any

    environment {
        KUBECONFIG = 'C:\\Users\\Sreen\\.kube\\config' // <-- Ensure this is correct for your Jenkins node
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/vickey-k/k8s-deploy.git'
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                bat 'kubectl apply -f k8s/deploy.yaml'
                bat 'kubectl apply -f k8s/svc.yaml'
		bat 'kubectl apply -f k8s/stateful.yaml' 
            }
        }
    }
}
