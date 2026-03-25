pipeline {
    agent any

    // ให้ Jenkins ดึงโค้ดโดยอัตโนมัติ (ไม่ skip) เพื่อให้มีไฟล์ใน Workspace
    options {
        skipDefaultCheckout(false)
    }

    environment {
        DOCKER_HUB_CREDENTIALS_ID = 'exam-narupon'
        DOCKER_REPO               = "famnekon/flask-docker-app"

        // Local Deployment Config
        DEV_APP_NAME              = "flask-app-dev"
        DEV_HOST_PORT             = "5001"
        PROD_APP_NAME             = "flask-app-prod"
        PROD_HOST_PORT            = "5000"
    }

    parameters {
        choice(name: 'ACTION', choices: ['Build & Deploy', 'Rollback'], description: 'เลือก Action ที่ต้องการ')
        string(name: 'ROLLBACK_TAG', defaultValue: '', description: 'ใส่ Image Tag สำหรับ Rollback (เช่น Git Short Hash)')
        choice(name: 'ROLLBACK_TARGET', choices: ['dev', 'prod'], description: 'เลือก Environment สำหรับ Rollback')
    }

    stages {
        // Stage 1: Checkout (ดึงโค้ดลงมาที่เครื่อง Jenkins Agent)
        stage('Checkout') {
            when { expression { params.ACTION == 'Build & Deploy' } }
            steps {
                echo "Checking out code from Repository..."
                checkout scm
            }
        }

        // Stage 2: Install & Test (ใช้ Python container ตรวจสอบความพร้อมของ Code)
        stage('Install & Test') {
            when { expression { params.ACTION == 'Build & Deploy' } }
            steps {
                echo "Testing inside Python Docker environment..."
                script {
                    // .inside จะทำการ Mount Workspace ปัจจุบันเข้าไปใน Container ให้อัตโนมัติ
                    docker.image('python:3.13-slim').inside {
                        sh '''
                            # ตรวจสอบว่ามีไฟล์ requirements.txt หรือไม่
                            if [ -f requirements.txt ]; then
                                pip install --no-cache-dir -r requirements.txt
                                # รัน pytest ถ้ามีโฟลเดอร์ tests หรือไฟล์ test_*.py
                                if [ -d tests ] || ls test_*.py >/dev/null 2>&1; then
                                    pytest -v --tb=short --junitxml=test-results.xml
                                else
                                    echo "No tests found, skipping..."
                                    touch test-results.xml # สร้างไฟล์หลอกไว้กัน junit พัง
                                fi
                            else
                                echo "Error: requirements.txt not found!"
                                exit 1
                            fi
                        '''
                    }
                }
            }
            post {
                always {
                    // เก็บผลการ Test (ถ้ามี)
                    junit allowEmptyResults: true, testResults: 'test-results.xml'
                }
            }
        }

        // Stage 3: Build & Push Docker Image ไปยัง Docker Hub
        stage('Build & Push Docker Image') {
            when { expression { params.ACTION == 'Build & Deploy' } }
            steps {
                script {
                    // กำหนด Tag: ถ้าเป็น main ใช้ git hash, ถ้าไม่ใช่ใช้ build number
                    def imageTag = (env.BRANCH_NAME == 'main') ? sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim() : "dev-${env.BUILD_NUMBER}"
                    env.IMAGE_TAG = imageTag

                    docker.withRegistry('https://index.docker.io/v1/', DOCKER_HUB_CREDENTIALS_ID) {
                        echo "Building image: ${DOCKER_REPO}:${env.IMAGE_TAG}"
                        def customImage = docker.build("${DOCKER_REPO}:${env.IMAGE_TAG}")

                        echo "Pushing images to Docker Hub..."
                        customImage.push()
                        if (env.BRANCH_NAME == 'main') {
                            customImage.push('latest')
                        }
                    }
                }
            }
        }

        // Stage 4: ขั้นตอนขออนุมัติก่อนขึ้น Production
        stage('Approval for Production') {
            when { 
                allOf {
                    expression { params.ACTION == 'Build & Deploy' }
                    branch 'main'
                }
            }
            steps {
                timeout(time: 1, unit: 'HOURS') {
                    input message: "อนุมัติการ Deploy Image Tag '${env.IMAGE_TAG}' ไปยัง PRODUCTION หรือไม่?"
                }
            }
        }

        // Stage 5: Deploy ไปยัง Docker ในเครื่องเดียวกัน (Local Deploy)
        stage('Deploy to PRODUCTION (Local Docker)') {
            when { 
                allOf {
                    expression { params.ACTION == 'Build & Deploy' }
                    branch 'main'
                }
            }
            steps {
                script {
                    sh """
                        echo "Deploying container ${PROD_APP_NAME}..."
                        docker pull ${DOCKER_REPO}:${env.IMAGE_TAG}
                        docker stop ${PROD_APP_NAME} || true
                        docker rm ${PROD_APP_NAME} || true
                        docker run -d --name ${PROD_APP_NAME} -p ${PROD_HOST_PORT}:5000 ${DOCKER_REPO}:${env.IMAGE_TAG}
                        docker ps --filter name=${PROD_APP_NAME}
                    """
                }
            }
        }

        // Stage 6: Rollback (ทำงานเฉพาะเมื่อเลือก ACTION = Rollback)
        stage('Execute Rollback') {
            when { expression { params.ACTION == 'Rollback' } }
            steps {
                script {
                    if (params.ROLLBACK_TAG.trim().isEmpty()) {
                        error "Error: กรุณาระบุ ROLLBACK_TAG เพื่อทำ Rollback"
                    }

                    def targetName = (params.ROLLBACK_TARGET == 'dev') ? env.DEV_APP_NAME : env.PROD_APP_NAME
                    def targetPort = (params.ROLLBACK_TARGET == 'dev') ? env.DEV_HOST_PORT : env.PROD_HOST_PORT
                    def rollbackImage = "${DOCKER_REPO}:${params.ROLLBACK_TAG.trim()}"

                    echo "Rolling back ${params.ROLLBACK_TARGET} to ${rollbackImage}"

                    sh """
                        docker pull ${rollbackImage}
                        docker stop ${targetName} || true
                        docker rm ${targetName} || true
                        docker run -d --name ${targetName} -p ${targetPort}:5000 ${rollbackImage}
                    """
                }
            }
        }
    }

    post {
        always {
            script {
                echo "Cleaning up workspace..."
                cleanWs()
            }
        }
        failure {
            echo 'Build Failed! กรุณาตรวจสอบ Console Output ของ Jenkins'
        }
    }
}