// Jenkinsfile voor de sample-app
// Staging: Docker op infra010 (waar Jenkins zelf draait)
// Productie: Docker op dmz010, via SSH (gebruiker deploy)
pipeline {
    agent any

    environment {
        PROD_DOCKER_HOST = 'ssh://deploy@192.0.2.10'
    }

    stages {
        stage('Build and deploy staging') {
            steps {
                // sample-app.sh bouwt het image en start de container samplerunning op poort 5050
                sh 'bash sample-app.sh'
            }
        }

        stage('Test staging') {
            steps {
                sh '''
                    for i in $(seq 1 10); do
                      if curl -fsS http://172.16.0.10:5050/ ; then
                        echo "Staging OK"
                        exit 0
                      fi
                      echo "Wachten op de sample-app ($i/10)..."
                      sleep 3
                    done
                    echo "Sample-app op staging antwoordt niet"
                    exit 1
                '''
            }
        }

        stage('Deploy production') {
            steps {
                sshagent(credentials: ['dmz010-deploy']) {
                    sh '''
                        set -e
                        export DOCKER_HOST="$PROD_DOCKER_HOST"
                        cd tempdir
                        docker build -t sampleapp .
                        docker rm -f sampleapp-prod 2>/dev/null || true
                        docker run -d --name sampleapp-prod --restart unless-stopped \
                          -p 127.0.0.1:5050:5050 sampleapp
                        docker ps --filter name=sampleapp-prod
                    '''
                }
            }
        }
    }
}
