pipeline {
    agent { label 'wsl-minikube' }
    triggers { pollSCM('H/2 * * * *') }
    options {
        disableConcurrentBuilds()
        skipDefaultCheckout()
        timeout(time: 30, unit: 'MINUTES')
    }
    environment {
        REGISTRY = 'localhost:8443'
        IMAGE_REPOSITORY = 'localhost:8443/theog-gtr/theog-gtr'
    }
    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    env.IMAGE_TAG = sh(script: 'git rev-parse HEAD', returnStdout: true).trim()
                }
            }
        }
        stage('Test and build') {
            steps {
                sh 'docker build --tag "$IMAGE_REPOSITORY:$IMAGE_TAG" .'
            }
        }
        stage('Publish to Harbor') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'harbor-theog-gtr', usernameVariable: 'HARBOR_USER', passwordVariable: 'HARBOR_TOKEN')]) {
                    sh '''
                        set +x
                        set -eu
                        DOCKER_CONFIG=$(mktemp -d)
                        export DOCKER_CONFIG
                        trap 'rm -f "$DOCKER_CONFIG/config.json"; rmdir "$DOCKER_CONFIG"' EXIT
                        printf '%s\n' "$HARBOR_TOKEN" | docker login "$REGISTRY" --username "$HARBOR_USER" --password-stdin
                        docker push "$IMAGE_REPOSITORY:$IMAGE_TAG"
                    '''
                }
            }
        }
    }
}
