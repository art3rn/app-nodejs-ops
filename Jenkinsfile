pipeline {
    agent any

    options {
        disableConcurrentBuilds()
    }

    environment {
        DOCKER_IMAGE = 'nodejs-app'
        DOCKER_CONTAINER = 'nodejs-app'
        DOCKER_HOST = 'unix:///Users/art3rn/.docker/run/docker.sock'
        PATH = "/usr/local/bin:/Applications/Docker.app/Contents/Resources/bin:${env.PATH}"
    }

    stages {
        stage('Checkout') {
            steps {
                dir('app') {
                    git url: 'https://github.com/art3rn/app-nodejs.git',
                        branch: 'main'
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                dir('app') {
                    script {
                        docker.build(env.DOCKER_IMAGE)
                    }
                }
            }
        }

        stage('Run Docker Container') {
            steps {
                // Zastąp poprzedni kontener przy kolejnym uruchomieniu.
                sh '''
                    docker info > /dev/null

                    if docker container inspect "$DOCKER_CONTAINER" > /dev/null 2>&1; then
                        docker rm -f "$DOCKER_CONTAINER"
                    fi
                '''

                script {
                    docker.image("${env.DOCKER_IMAGE}:latest").run(
                        "--name ${env.DOCKER_CONTAINER} -p 127.0.0.1:3000:3000"
                    )
                }
            }
        }
    }
}
