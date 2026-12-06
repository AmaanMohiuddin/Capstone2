pipeline {
    agent any

    environment {
        DOCKERHUB_CREDENTIALS = credentials('dockerhub-credentials')
        IMAGE_NAME = "amaanquadri14/website"
        IMAGE_TAG = "latest"
    }

    stages {
        stage('Check Date') {
            steps {
                script {
                    def day = new java.text.SimpleDateFormat("d").format(new Date())
                    echo "Today is the ${day}th of the month."
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME:$IMAGE_TAG .'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                sh 'echo $DOCKERHUB_CREDENTIALS_PSW | docker login -u $DOCKERHUB_CREDENTIALS_USR --password-stdin'
                sh 'docker push $IMAGE_NAME:$IMAGE_TAG'
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                // We use simple commands here. No YAML parsing to break.
                // The "|| true" means "if it already exists, ignore the error and keep going"
                sh 'kubectl create deployment website --image=$IMAGE_NAME:$IMAGE_TAG --replicas=2 || true'
                sh 'kubectl set image deployment/website website=$IMAGE_NAME:$IMAGE_TAG'
                sh 'kubectl expose deployment website --type=NodePort --port=80 --target-port=80 --node-port=30008 || true'
            }
        }
    }
}
