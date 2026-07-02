pipeline {
    agent any

    stages {

        stage('git clone') {
            steps {
                git branch: 'main', url: 'https://github.com/amitopenwriteup/javadocker.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }
	    stage('list down') {
            steps {
               sh 'ls target' 
            }
        }

    }
}
