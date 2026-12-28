
pipeline {

    agent {
        label 'ROBOSHOP'
    }

    options {
        timestamps()
        disableConcurrentBuilds()
        skipDefaultCheckout(true)
    }

    environment {
        AWS_ACCOUNT_ID = 'YOUR_AWS_ACCOUNT_ID'
        AWS_REGION = 'YOUR_AWS_REGION'

        ECR_REPOSITORY = 'python-eks-cicd'
    }

    stages {

        stage('Checkout Code from GitHub') {
            steps {
                echo 'Checking out code from GitHub'

                checkout scm

                sh '''
                    echo "Git Commit: $(git rev-parse --short HEAD)"
                    echo "Workspace: $WORKSPACE"
                    ls -la
                '''
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    python3 --version

                    python3 -m venv .venv

                    . .venv/bin/activate

                    pip install --upgrade pip

                    pip install -r requirements.txt
                '''
            }
        }

        stage('Unit Testing') {
            steps {
                sh '''
                    . .venv/bin/activate

                    pytest tests/ --junitxml=test-results.xml
                '''
            }

            post {
                always {
                    junit allowEmptyResults: true,
                          testResults: 'test-results.xml'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool 'SonarScanner'

                    withSonarQubeEnv('SonarQube') {
                        sh """
                            ${scannerHome}/bin/sonar-scanner \
                            -Dsonar.projectKey=${SONAR_PROJECT_KEY} \
                            -Dsonar.sources=. \
                            -Dsonar.tests=tests \
                            -Dsonar.exclusions=.venv/**,.git/**,**/__pycache__/**
                        """
                    }
                }

                echo 'COMPLETED: SonarQube Analysis'
            }
        }

        stage('SonarQube Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    script {
                        def qualityGate = waitForQualityGate(
                            abortPipeline: true
                        )

                        echo "Quality Gate Status: ${qualityGate.status}"
                    }
                }

                echo 'COMPLETED: SonarQube Quality Gate'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build \
                    -t python-eks-cicd:${BUILD_NUMBER} .
                '''

                echo 'Docker image build completed successfully'
            }
        }

        stage('Trivy Image Scan') {
            steps {
                sh '''
                    trivy image \
                    --severity HIGH,CRITICAL \
                    --exit-code 1 \
                    python-eks-cicd:${BUILD_NUMBER}
                '''

                echo 'Trivy security scan completed successfully'
            }
        }

        stage('Push Image to AWS ECR') {
            steps {
                sh '''
                    set -e

                    ECR_URI="${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"

                    aws sts get-caller-identity

                    aws ecr get-login-password \
                    --region "${AWS_REGION}" |
                    docker login \
                    --username AWS \
                    --password-stdin "${ECR_URI}"

                    docker tag \
                    python-eks-cicd:${BUILD_NUMBER} \
                    ${ECR_URI}/${ECR_REPOSITORY}:${BUILD_NUMBER}

                    docker push \
                    ${ECR_URI}/${ECR_REPOSITORY}:${BUILD_NUMBER}

                    echo "Docker image pushed to ECR successfully"
                '''

                echo 'COMPLETED: Push Image to AWS ECR'
            }
        }

        stage('Deploy to Amazon EKS') {
            steps {
                sh '''
                    set -e

                    ECR_URI="${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"

                    IMAGE_URI="${ECR_URI}/${ECR_REPOSITORY}:${BUILD_NUMBER}"

                    aws eks update-kubeconfig \
                    --region "${AWS_REGION}" \
                    --name "${EKS_CLUSTER_NAME}"

                    echo "Checking EKS cluster nodes"

                    kubectl get nodes

                    echo "Deploying application to EKS"

                    kubectl -n "${K8S_NAMESPACE}" set image \
                    deployment/python-app \
                    python-app="${IMAGE_URI}"

                    echo "Waiting for deployment rollout"

                    kubectl -n "${K8S_NAMESPACE}" rollout status \
                    deployment/python-app \
                    --timeout=300s

                    echo "Checking application pods"

                    kubectl -n "${K8S_NAMESPACE}" get pods

                    kubectl -n "${K8S_NAMESPACE}" get services
                '''

                echo 'COMPLETED: Deploy to Amazon EKS'
            }
        }
    }

    post {

        success {
            echo '''
            =========================================
                 CI/CD PIPELINE SUCCESSFUL
            =========================================
            SonarQube Analysis       : COMPLETED
            SonarQube Quality Gate   : COMPLETED
            Push Image to AWS ECR    : COMPLETED
            Deploy to Amazon EKS    : COMPLETED
            =========================================
            '''
        }

        failure {
            echo 'CI/CD PIPELINE FAILED. Please check the failed stage.'
        }

        always {
            echo "Build Number: ${BUILD_NUMBER}"
            echo "Build Result: ${currentBuild.currentResult}"
        }
    }
}
