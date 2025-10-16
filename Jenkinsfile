pipeline {
    agent any
    stages {
        stage("Checkout") {
            steps {
                git "https://github.com/KetanKhanapure/KetanKhanapure.git"
            }
        }
        stage("Build") {
            steps {
                sh "mvn compile"
            }
        }
        stage("Test") {
            steps {
                sh "mvn test"
            }
        }
    }
}
