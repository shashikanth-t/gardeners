pipeline {
    agent any
       environment {
        PATH = "/opt/maven/bin:$PATH"
    }
    stages {
        stage('Checkout') {
            steps {
				git credentialsId: 'git_credentials', url: 'https://github.com/shashikanth-t/gardeners.git'
                echo 'Code Checkout done sucessfully.'
            }
			}
            stage('CodeBuild') {
            steps {
                    sh 'mvn clean install'
                    echo 'Code build done sucessfully.'
            }
            }
         stage('CodeDeploy') {
            steps {
           sshagent(['deploy_user']) {
               
               sh "scp -o StrictHostKeyChecking=no /var/lib/jenkins/workspace/PJOB-2/target/gardeners-0.0.1-SNAPSHOT.war  ec2-user@13.58.124.169:/opt/apache-tomcat-9.0.118/webapps"
                            }         
            }
            }            
		}
	}
