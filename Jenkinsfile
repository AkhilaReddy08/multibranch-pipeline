pipeline {
    agent any
    stages {
        stage ("Build") {
            steps {
                sh 'docker build -t akhila8/abinay:train .'
            }
        }
        stage ("Deploy") {
            steps {
                sh 'docker run -itd --name train -p 9999:80 akhila8/abinay:train'
            }
        }
    }
}
