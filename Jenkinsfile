pipeline {
    agent any

    stages {
        stage('Check Out') {
            steps {
               checkout scmGit(branches: [[name: '*/main']], extensions: [], userRemoteConfigs: [[credentialsId: 'githubtoken', url: 'https://github.com/shoroukhatem/solar-system.git']])
            }
        }
		
		stage('Install Dependencies') {
            steps {
              sh '''
				sudo apt update ;
				sudo apt install nodejs -y ;
				sudo apt install npm -y ;
				npm install -y ;
			  '''
            }
		}
		
		stage('Build front end') {
            steps {
              sh '''
				cd /opt/solar-system/frontend
				docker build -d -t 'frontend-test' .

			  '''
            }
        }
		stage('Build back end') {
            steps {
              sh '''
				cd /opt/solar-system/backend
				docker build -d -t 'backend-test' .
			  '''
            }
        }
		
		stage('Test') {
            steps {
              sh '''
			  npm test
			  npm run coverage
			  '''
            }
        }
		
		
		stage('create Images and deploy') {
            steps {
              sh '''
			   docker compose up -d
			  '''
            }
        }
		
		stage('Health check') {
            steps {
              sh '''
			   stat_count=$(docker ps -a | grep 'UP' | wc -l)
			   if [$(stat_count)-eq 3];
			   then
				echo "all containers running fine"  
			   else
				echo "there is something wrong with the containe"
				exit 1
				fi
			  '''
            }
        }
    }
}

