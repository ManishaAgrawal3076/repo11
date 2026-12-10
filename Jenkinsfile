pipeline {
    agent any

    stages {
        stage('Compile') {
            steps {
                bat 'javac --release 21 HelloWorld.java'
            }
        }
        stage('Run'){
            steps{
                bat 'java HelloWorld'
            }
        }
       
        
    }
}
