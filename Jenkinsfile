pipeline {
    agent any
    stages {
        stage('Clone GitHub Repository') {
            steps {
                git branch: 'main', url: 'https://github.com/Manimaran200413/git-practice.git'
            }
        }
        stage('Deploy to Nginx') {
            steps {
                sshagent(['nginx-server']) {
                    sh '''
                        scp -o StrictHostKeyChecking=no -r * ubuntu@43.204.237.45 :/usr/share/nginx/html/
                    '''
                }
            }
        }
    }
}
