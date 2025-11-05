pipeline {
    agent any

    environment {
        PROJECT_NAME = "jenkins-pipline-"
        DEPLOY_PATH = "/var/www/html/${PROJECT_NAME}"
        SERVER_IP = "13.49.80.18"
        FINAL_LINK = "http://${SERVER_IP}/${PROJECT_NAME}/index.html"
    }

    stages {

        stage('Clone Repository') {
            steps {
                echo "🔄 Cloning the project repository..."
                // Jenkins will clone it into /var/lib/jenkins/workspace/<job-name>/
                git branch: 'main', url: 'https://github.com/Shivamgarud8/jenkins-pipline-.git'
                echo "✅ Repository cloned successfully!"
            }
        }

        stage('Build') {
            steps {
                echo "⚙️ Building the project..."
                // You can add any build steps if needed
                echo "✅ Build completed!"
            }
        }

        stage('Deploy') {
            steps {
                echo "🚀 Starting deployment process..."
                sh '''
                # Create deployment folder if not exists
                sudo mkdir -p ${DEPLOY_PATH}

                # Copy only the cloned repo content to /var/www/html/<project>
                echo "📦 Copying project files..."
                sudo cp -r * ${DEPLOY_PATH}/

                echo ""
                echo "✅ Files successfully copied to ${DEPLOY_PATH}"
                echo "🎉 Pipeline completed successfully!"
                echo "🌐 Your static site is live at:"
                echo "👉 ${FINAL_LINK}"
                '''
            }
        }
    }

    post {
        success {
            echo "✅ All stages completed successfully!"
            echo "🌐 Your static website is available at: ${FINAL_LINK}"
        }
        failure {
            echo "❌ Pipeline failed. Please check the Jenkins console output for details."
        }
    }
}
