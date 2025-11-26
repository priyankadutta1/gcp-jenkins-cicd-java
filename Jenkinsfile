pipeline {
    agent any

    tools {
        maven 'Maven-3'
        jdk 'JDK17'
    }

    environment {
        PROJECT_ID = 'internal-sandbox-446612'
        REGION = 'asia-south1'
        REPO = 'java-app-repo'
        IMAGE = 'java-app'
        GCP_SA = 'gcp-sa-json'
    }

    stages {

        stage('Checkout') {
            steps { checkout scm }
        }

        stage('Build') {
            steps { sh "mvn clean package -DskipTests" }
        }

        stage('Build Docker Image') {
            steps {
                withCredentials([file(credentialsId: GCP_SA, variable: 'GOOGLE_APPLICATION_CREDENTIALS')]) {
                    sh '''
                        gcloud auth activate-service-account --key-file=$GOOGLE_APPLICATION_CREDENTIALS
                        gcloud auth configure-docker ${REGION}-docker.pkg.dev -q
                        docker build -t ${REGION}-docker.pkg.dev/${PROJECT_ID}/${REPO}/${IMAGE}:latest .
                    '''
                }
            }
        }

        stage('Push Image') {
            steps {
                sh "docker push ${REGION}-docker.pkg.dev/${PROJECT_ID}/${REPO}/${IMAGE}:latest"
            }
        }

        stage('Deploy to GKE') {
            steps {
                sh '''
                    kubectl apply -f deployment.yaml
                    kubectl apply -f service.yaml
                '''
            }
        }
    }
}
