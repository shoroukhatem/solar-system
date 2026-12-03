pipeline {
    agent any

    stages {
        stage('Check Out') {
            steps {
               checkout scmGit(branches: [[name: '*/main']], extensions: [], userRemoteConfigs: [[credentialsId: 'githubtoken', url: 'https://github.com/shoroukhatem/solar-system.git']])
            }
        }
		

		
		stage('Build front end') {
            steps {
              sh '''
				cd /opt/solar-system/frontend
				sudo docker build -t 'frontend-test' .

			  '''
            }
        }
		stage('Build back end') {
            steps {
              sh '''
				cd /opt/solar-system/backend
				sudo docker build -t 'backend-test' .
			  '''
            }
        }
		
		
		stage('create Images and deploy') {
            steps {
              sh '''
			cd /opt/solar-system
			   sudo docker compose up -d
			  '''
            }
        }
		
		stage('Health check') {
            steps {
              sh '''
			   stat_count=$(sudo docker ps -a | grep 'UP' | wc -l)
			   if [ "$stat_count" -eq 3 ];
			   then
				echo "all containers running fine"  
			   else
				echo "there is something wrong with the containe"
				exit 1
				fi
			  '''
            }
        }
		
		stage('Test') {
            steps {
              sh '''
		         sudo docker exec nodejs-backend  npm test 
				sudo docker exec nodejs-backend npm run coverage
			  '''
            }
        }
    }
}

