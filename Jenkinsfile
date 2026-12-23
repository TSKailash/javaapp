pipeline{
  agent any{
    stages{
      stage('checkout'){
        steps{ 
          echo 'Downloading'
          checkout scm
        }
      }
      stage('check java'){
        steps{ 
          sh 'java --version'
          sh 'javac --version'
        }
      }
      stage('compile java code'){
        steps{ 
          echo 'Compiling java app'
          sh 'javac Hello.java'
        }
      }
      stage('run java code'){
        steps{ 
          echo 'Executing java app'
          sh 'java Hello'
        }
      }
    }
  }
}
