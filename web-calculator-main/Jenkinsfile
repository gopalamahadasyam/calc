pipeline {
    agent any
    stages {
        stage ( 'scm' ){
            steps {
                git branch: 'main', url: 'https://github.com/gopalamahadasyam/calc.git'
            }
            
        }
        stage('build'){
            steps{ 
                dir('web-calculator-main'){
                    sh 'ls -l'
                sh 'mvn clean install'
                }
            }
        }
    }
}
