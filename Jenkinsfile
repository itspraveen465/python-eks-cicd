pipeline {
    agent {
        node { label 'ROBOSHOP'}
    }

    environment {
        AWS_REGION = 'us-east-1'
        AWS_ACCOUNT_ID = '312957452862'
        ECR_REPO = 'roboshop/python'
        IMAGE_TAG = "${BUILD_NUMBER}"
        ECR_URL = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
    }

    options {
        timestamps()
        disableConcurrentBuilds() 
        timeout(time: 15, unit: 'MINUTES')
    }

    stages {

        stage('Checkout SCM') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    python3 -m venv .venv
                    . .venv/bin/activate
                    pip install -r requirements.txt
                '''
            }
        }

        

        stage('Docker Build') {
            steps {
                sh '''
                    docker build -t ${ECR_REPO}:${IMAGE_TAG} .
                    docker tag ${ECR_REPO}:${IMAGE_TAG} \
                    ${ECR_URL}/${ECR_REPO}:${IMAGE_TAG}
                '''
            }
        }

        stage('Trivy Image Scan') {
            steps {
                sh '''
                    trivy image --scanners vuln --vuln-type os --exit-code 1 --severity HIGH,CRITICAL ${ECR_REPO}:${IMAGE_TAG}
                    
                    

                '''
            }
        }

        stage('Push to ECR') {
            steps {
                
                    sh '''
                        aws ecr get-login-password --region ${AWS_REGION} |
                        docker login --username AWS --password-stdin ${ECR_URL}

                        docker push ${ECR_URL}/${ECR_REPO}:${IMAGE_TAG}
                        
                    '''
                }
            
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed. Please check Jenkins logs.'
        }
    }
}
