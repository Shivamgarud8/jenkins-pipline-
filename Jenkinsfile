pipeline {
    agent any

    environment {
        PROJECT_NAME = "jenkins-pipline-"          // Folder name for deployment
        DEPLOY_PATH = "/var/www/html/${PROJECT_NAME}"
        SERVER_IP = "13.49.80.18"
        FINAL_LINK = "http://${SERVER_IP}/${PROJECT_NAME}/index.html"
    }

    stages {

        stage('Clone Repository') {
            steps {
                echo "🔄 Cloning the project repository..."
                git branch: 'main', url: 'https://github.com/Shivamgarud8/jenkins-pipline-.git'
                echo "✅ Repository cloned successfully!"
            }
        }

        stage('Build') {
            steps {
                echo "⚙️ Building the project..."
                // Add your actual build steps here if needed
                echo "✅ Build completed!"
            }
        }

        stage('Deploy') {
            steps {
                echo "🚀 Starting deployment process..."
                sh '''
                sudo mkdir -p ${DEPLOY_PATH}
                sudo cp -r /var/lib/jenkins/workspace/${PROJECT_NAME}/* ${DEPLOY_PATH}/
                echo "✅ Files successfully copied to ${DEPLOY_PATH}"
                echo ""
                echo "🎉 Pipeline completed successfully!"
                echo "🌐 You can view your static website at:"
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
