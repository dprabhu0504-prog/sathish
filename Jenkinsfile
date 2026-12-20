pipeline {

    agent any

    options {
        skipDefaultCheckout(true)
    }

    stages {

        stage('1. Checkout') {

            steps {

                echo 'Stage 1: Getting HTML code from GitHub'

                checkout scm

                echo 'GitHub checkout completed'

            }
        }

        stage('2. Build and Test') {

            steps {

                echo 'Stage 2: Validating HTML website'

                sh '''
                    echo "Checking HTML file..."

                    test -f index.html

                    grep -qi '<html' index.html

                    echo "HTML validation passed"
                '''

            }
        }

        stage('3. Deploy') {

            steps {

                echo 'Stage 3: Deploying HTML website'

                sh '''
                    echo "Copying HTML file to Nginx..."

                    install -m 644 index.html /var/www/html-jenkins-project/index.html

                    echo "Deployment completed successfully"
                '''

            }
        }

    }

    post {

        success {
            echo 'SUCCESS: All three pipeline stages completed!'
        }

        failure {
            echo 'FAILED: Check the Jenkins console output.'
        }

    }

}
