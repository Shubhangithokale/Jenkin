pipeline {
    agent any

    stages {
        stage('Setup Apache') {
            steps {
                sh '''
                sudo yum install httpd -y
                '''
            }
        }
        stage('Start Apache') {
            steps {
                sh '''
                sudo systemctl start httpd
                '''
            }
        }

        stage('Deploy Web Page') {
            steps {
                sh '''
                cd /var/www/html
                echo "<h1> Hello!! Jenkins Practical using Pipeline </h1>" > index.html
                sudo chmod 777 index.html
                '''
            }
        }

        stage('Restart Apache') {
            steps {
                sh '''
                sudo systemctl restart httpd
                '''
            }
        }
    }
}
