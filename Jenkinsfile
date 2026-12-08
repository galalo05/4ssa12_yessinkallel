
pipeline {
    agent any

    environment {
        // Format demande: nomprenom_classe_nomProjet
        DOCKER_IMAGE = "yessinkallel_4ssa12_appgestionprojets"
        DOCKER_TAG = "${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Maven Build & Package') {
            steps {
                dir('backend') {
                    sh 'chmod +x mvnw && ./mvnw clean install package -DskipTests'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                dir('backend') {
                    withSonarQubeEnv('SonarQube') {
                        withCredentials([string(credentialsId: 'sonarqube-token', variable: 'SONAR_TOKEN')]) {
                            sh './mvnw org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.token=$SONAR_TOKEN'
                        }
                    }
                }
            }
        }

        stage('Docker Build') {
            steps {
                dir('backend') {
                    sh "docker build -t ${DOCKER_IMAGE}:${DOCKER_TAG} -t ${DOCKER_IMAGE}:latest ."
                }
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh 'echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin'
                    sh "docker tag ${DOCKER_IMAGE}:latest ${DOCKER_USER}/${DOCKER_IMAGE}:latest"
                    sh "docker push ${DOCKER_USER}/${DOCKER_IMAGE}:latest"
                }
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker compose up -d --build mysql backend'
            }
        }
	stage('Docker Deploy') {
            steps {
                sh 'docker rm -f devops-mysql devops-prometheus devops-grafana devops-spring-backend devops-frontend 2>/dev/null || true'
                sh 'docker compose up -d --build mysql backend prometheus grafana'
                sh 'docker ps'
            }
        }
    }
}
