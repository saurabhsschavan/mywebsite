pipeline {
    agent { label 'aws-slave' }   // <- this makes Jenkins spin up a temp EC2 automatically
    triggers {
        githubPush()   // fires when the webhook rings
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
                // Uses Jenkins-managed SSH credential instead of a hardcoded key file
                sshagent(credentials: ['webserver-ssh-key']) {
                    sh '''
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
            echo 'Job finished — this temp EC2 slave will go idle and AWS will terminate it shortly.'
        }
    }
}
