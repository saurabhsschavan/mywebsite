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
        stage('Build & Validate') {
            steps {
                echo 'Validating static site files...'
                sh '''
                    echo "Checking required files exist..."
                    test -f index.html || { echo "ERROR: index.html not found"; exit 1; }

                    echo "Validating JavaScript syntax..."
                    for f in $(find . -name "*.js" -not -path "./.git/*"); do
                        node --check "$f" || { echo "ERROR: Syntax error in $f"; exit 1; }
                    done

                    echo "Listing final build contents:"
                    ls -la
                '''
            }
        }
        stage('Deploy') {
            steps {
                sshagent(credentials: ['webserver-ssh-key']) {
                    sh '''
                        ssh -o StrictHostKeyChecking=no ubuntu@172.31.32.134 "sudo mkdir -p /var/www/html && sudo chown -R ubuntu:ubuntu /var/www/html"
                        rsync -avz --exclude='.git' --exclude='Jenkinsfile' -e "ssh -o StrictHostKeyChecking=no" \
                        ./ ubuntu@172.31.32.134:/var/www/html/
                    '''
                }
            }
        }
        stage('Verify') {
            steps {
                sshagent(credentials: ['webserver-ssh-key']) {
                    sh '''
                        echo "Checking deployed files on server..."
                        ssh -o StrictHostKeyChecking=no ubuntu@172.31.32.134 "ls -la /var/www/html/"

                        echo "Checking nginx config and service status..."
                        ssh -o StrictHostKeyChecking=no ubuntu@172.31.32.134 "sudo nginx -t && sudo systemctl is-active nginx"

                        echo "Checking site responds over HTTP..."
                        STATUS=$(curl -s -o /dev/null -w "%{http_code}" http://172.31.32.134/)
                        if [ "$STATUS" != "200" ]; then
                            echo "ERROR: Site returned HTTP $STATUS instead of 200"
                            exit 1
                        fi
                        echo "Site is live and returned HTTP 200."
                    '''
                }
            }
        }
    }
    post {
        success {
            echo 'Deployed and verified successfully.'
        }
        failure {
            echo 'Build, deployment, or verification failed — check console logs.'
        }
        always {
            echo 'Job finished.'
        }
    }
}
