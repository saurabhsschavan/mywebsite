pipeline {
    agent any
    triggers {
        githubPush()
    }
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/saurabhsschavan/mywebsite.git'
            }
        }
        stage('Build') {
            steps {
                echo 'Nothing to compile for a static site — just verifying files exist'
                sh 'ls -la'
            }
        }
        stage('Deploy') {
            steps {
                sshagent(credentials: ['webserver-ssh-key']) {
                    sh '''
                        ssh -o StrictHostKeyChecking=no ubuntu@172.31.32.134 "sudo mkdir -p /var/www/html && sudo chown -R ubuntu:ubuntu /var/www/html"
                        rsync -avz -e "ssh -o StrictHostKeyChecking=no" \
                        ./ ubuntu@172.31.32.134:/var/www/html/
                    '''
                }
            }
        }
    }
    post {
        success {
            echo 'Deployed successfully.'
        }
        failure {
            echo 'Deployment failed — check console logs.'
        }
        always {
            echo 'Job finished.'
        }
    }
}
