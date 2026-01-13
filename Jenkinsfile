pipeline {
    agent any

    environment {
        // TODO: Docker Hub 사용자명으로 변경
        DOCKER_IMAGE = 'dirak4545/inforsion-server'
        DOCKER_TAG = "${BUILD_NUMBER}"
        DOCKER_CREDENTIALS_ID = 'docker-hub-credentials'

        // TODO: GitHub 레포지토리 URL로 변경
        APP_REPO = 'https://github.com/Inforsion/inforsion-server.git'
        APP_BRANCH = 'main'
        APP_DIR = 'app'

        // TODO: EC2 인스턴스 퍼블릭 IP 또는 도메인으로 변경
        EC2_HOST = 'YOUR_EC2_PUBLIC_IP_OR_DOMAIN'
    }

    stages {
        stage('Checkout App') {
            steps {
                echo '📥 애플리케이션 코드 체크아웃 중...'
                dir(APP_DIR) {
                    git branch: "${APP_BRANCH}", url: "${APP_REPO}"
                }
            }
        }

        stage('Test') {
            steps {
                echo '🧪 테스트 실행 중...'
                dir(APP_DIR) {
                    sh '''
                        chmod +x gradlew
                        ./gradlew test --no-daemon
                    '''
                }
            }
            post {
                always {
                    junit "${APP_DIR}/**/build/test-results/test/*.xml"
                }
            }
        }

        stage('Build') {
            steps {
                echo '🔨 빌드 중...'
                dir(APP_DIR) {
                    sh './gradlew clean build -x test --no-daemon'
                }
            }
        }

        stage('Docker Build') {
            steps {
                echo '🐳 Docker 이미지 빌드 중...'
                dir(APP_DIR) {
                    sh """
                        docker build -t ${DOCKER_IMAGE}:${DOCKER_TAG} .
                        docker tag ${DOCKER_IMAGE}:${DOCKER_TAG} ${DOCKER_IMAGE}:latest
                    """
                }
            }
        }

        stage('Docker Push') {
            steps {
                echo '📤 Docker Hub에 푸시 중...'
                script {
                    docker.withRegistry('https://index.docker.io/v1/', DOCKER_CREDENTIALS_ID) {
                        sh """
                            docker push ${DOCKER_IMAGE}:${DOCKER_TAG}
                            docker push ${DOCKER_IMAGE}:latest
                        """
                    }
                }
            }
        }

        stage('Deploy') {
            steps {
                echo '🚀 EC2 서버에 배포 중...'
                script {
                    sshagent(['ec2-ssh-credentials']) {
                        sh """
                            ssh -o StrictHostKeyChecking=no ubuntu@\${EC2_HOST} '
                                cd /home/ubuntu/inforsion-infra &&
                                git pull origin main &&
                                export DOCKER_IMAGE=${DOCKER_IMAGE} &&
                                export DOCKER_TAG=${DOCKER_TAG} &&
                                docker-compose pull app &&
                                docker-compose up -d app
                            '
                        """
                    }
                }
            }
        }
    }

    post {
        success {
            echo '✅ 빌드 성공!'
            echo "Docker 이미지: ${DOCKER_IMAGE}:${DOCKER_TAG}"
            echo "Docker 이미지: ${DOCKER_IMAGE}:latest"
        }
        failure {
            echo '❌ 빌드 실패!'
        }
        always {
            sh 'docker image prune -f || true'
        }
    }
}
