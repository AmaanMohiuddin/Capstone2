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
                // This writes a Kubernetes YAML file and applies it. It creates the deployment AND service.
                sh """
                cat <<EOF | kubectl apply -f -
                apiVersion: apps/v1
                kind: Deployment
                metadata:
                  name: website
                spec:
                  replicas: 2
                  selector:
                    matchLabels:
                      app: website
                  template:
                    metadata:
                      labels:
                        app: website
                    spec:
                      containers:
                      - name: website
                        image: $IMAGE_NAME:$IMAGE_TAG
                        ports:
                        - containerPort: 80
                ---
                apiVersion: v1
                kind: Service
                metadata:
                  name: website
                spec:
                  type: NodePort
                  selector:
                    app: website
                  ports:
                    - port: 80
                      targetPort: 80
                      nodePort: 30008
                EOF
                """
            }
        }
    }
}
