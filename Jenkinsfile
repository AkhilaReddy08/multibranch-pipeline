pipeline {
    agent any
    stages {
        stage ("Build") {
            steps {
                sh 'docker build -t akhila8/abinay:bus .'
            }
        }
        
        stage ("Deploy") {
            steps {
                sh 'docker run -itd --name bus -p 8888:80 akhila8/abinay:bus'
            }
        }
    }
}
