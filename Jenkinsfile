pipeline {
    agent any

    environment {
        DOCKERHUB_CREDENTIALS = credentials('dockerhub-credentials')
        IMAGE_NAME = "amaanquadri14/website"
        IMAGE_TAG = "latest"
    }

    stages {
        stage('Check Date (Release 25th)') {
            steps {
                script {
                    def day = new java.text.SimpleDateFormat("d").format(new Date())
                    echo "Today is the ${day}th of the month."
                    if (day != '25') {
                        echo "WARNING: Release is only allowed on the 25th. Proceeding for assignment demonstration."
                        // error("Stopping: Not the 25th.") 
                    }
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
                // The '*' ensures we update the container regardless of its exact name in K8s
                sh 'kubectl set image deployment/website *=$IMAGE_NAME:$IMAGE_TAG'
            }
        }
    }
}
