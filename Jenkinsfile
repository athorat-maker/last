pipeline {
    agent any

    environment {
        MR_REPO   = "athorat2003/mr"
        MAIN_REPO = "athorat2003/main"
        GRADLE_USER_HOME = "${WORKSPACE}/.gradle"
        GRADLE_OPTS = "-Xmx768m -XX:MaxMetaspaceSize=384m -Dorg.gradle.daemon=false -Dorg.gradle.workers.max=2"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm

                script {
                    env.SHORT_COMMIT = sh(
                        script: 'git rev-parse --short HEAD',
                        returnStdout: true
                    ).trim()
                }
            }
        }

        stage('Checkstyle') {
            when {
                expression { env.BRANCH_NAME != 'main' }
            }
            steps {
                sh './gradlew --no-daemon --stacktrace checkstyleMain checkstyleTest'
            }
            post {
                always {
                    archiveArtifacts(
                        artifacts: 'build/reports/checkstyle/**/*.html',
                        allowEmptyArchive: true
                    )
                }
            }
        }

        stage('Test') {
            when {
                expression { env.BRANCH_NAME != 'main' }
            }
            steps {
                sh './gradlew --no-daemon --stacktrace --info test'
            }
            post {
                always {
                    junit 'build/test-results/test/*.xml'
                    archiveArtifacts(
                        artifacts: 'build/reports/tests/**/*',
                        allowEmptyArchive: true
                    )
                }
            }
        }

        stage('Build') {
            steps {
                sh './gradlew --no-daemon --stacktrace bootJar'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    def imageRepo = (env.BRANCH_NAME == 'main') ? env.MAIN_REPO : env.MR_REPO
                    sh "docker build -t ${imageRepo}:${env.SHORT_COMMIT} ."
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    script {
                        def imageRepo = (env.BRANCH_NAME == 'main') ? env.MAIN_REPO : env.MR_REPO
                        sh 'echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin'
                        sh "docker push ${imageRepo}:${env.SHORT_COMMIT}"
                        sh 'docker logout || true'
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully'
        }
        failure {
            echo 'Pipeline failed'
        }
        always {
            cleanWs()
        }
    }
}
