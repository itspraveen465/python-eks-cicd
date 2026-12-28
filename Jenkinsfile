pipeline {
    agent { label 'ROBOSHOP' }   // agent with Python 3, Docker, AWS CLI and git

    parameters {
        string(name: 'AWS_REGION', defaultValue: 'us-west-2', description: 'AWS region for ECR')
        string(name: 'ECR_REPO',   defaultValue: 'myapp',     description: 'ECR repository name')
    }

    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '20'))
        timeout(time: 30, unit: 'MINUTES')
    }

    environment {
        AWS_CREDS_ID = 'aws-creds'   // ID of the credential stored in Jenkins
    }

    stages {

        stage('Setup') {
            steps {
                sh '''
                    python3 -m venv .venv
                    . .venv/bin/activate
                    pip install --upgrade pip
                    pip install -r requirements.txt -r requirements-dev.txt
                '''
            }
        }

        stage('Lint') {
            steps {
                sh '''
                    . .venv/bin/activate
                    ruff check .
                    black --check .
                '''
            }
        }

        stage('Test') {
            steps {
                sh '''
                    . .venv/bin/activate
                    mkdir -p reports
                    pytest --junitxml=reports/junit.xml \
                           --cov=app --cov-report=xml:reports/coverage.xml \
                           --cov-fail-under=80
                '''
            }
            post {
                always {
                    junit 'reports/junit.xml'
                }
            }
        }

        stage('Build Image') {
            steps {
                script {
                    def sha = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
                    env.IMAGE_TAG = "${sha}-${env.BUILD_NUMBER}"
                }
                sh 'docker build -t $ECR_REPO:$IMAGE_TAG .'
            }
        }

        stage('Scan Image') {
            steps {
                sh '''
                    docker run --rm \
                      -v /var/run/docker.sock:/var/run/docker.sock \
                      aquasec/trivy:latest image \
                      --severity CRITICAL,HIGH --ignore-unfixed --exit-code 1 \
                      $ECR_REPO:$IMAGE_TAG
                '''
            }
        }

        stage('Push to ECR') {
            when { branch 'main' }
            steps {
                withCredentials([aws(credentialsId: env.AWS_CREDS_ID,
                                     accessKeyVariable: 'AWS_ACCESS_KEY_ID',
                                     secretKeyVariable: 'AWS_SECRET_ACCESS_KEY')]) {
                    script {
                        env.ACCOUNT_ID = sh(
                            script: 'aws sts get-caller-identity --query Account --output text',
                            returnStdout: true).trim()
                    }
                    sh '''
                        export AWS_DEFAULT_REGION=$AWS_REGION
                        REGISTRY=$ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com

                        # Create the repository on first use
                        aws ecr describe-repositories --repository-names $ECR_REPO >/dev/null 2>&1 || \
                          aws ecr create-repository --repository-name $ECR_REPO \
                            --image-tag-mutability IMMUTABLE \
                            --image-scanning-configuration scanOnPush=true

                        aws ecr get-login-password | docker login --username AWS --password-stdin $REGISTRY
                        docker tag $ECR_REPO:$IMAGE_TAG $REGISTRY/$ECR_REPO:$IMAGE_TAG
                        docker push $REGISTRY/$ECR_REPO:$IMAGE_TAG
                        echo "Pushed $REGISTRY/$ECR_REPO:$IMAGE_TAG"
                    '''
                }
            }
        }
    }

    post {
        always {
            sh 'docker rmi -f $ECR_REPO:$IMAGE_TAG || true'
            cleanWs()
        }
        failure {
            echo 'Pipeline failed. Check the stage logs above.'
        }
    }
}