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
				cd /opt/solar-system/backend
				sudo npm install

			  '''
            }
        }
		stage('Test') {
            steps {
      		  sh '''
		  cd /opt/solar-system/backend
		         sudo  npm test 
				sudo npm run coverage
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
		 stat_count=$(sudo docker ps --filter "status=running" -q | wc -l)

            echo "Running containers: $stat_count"

            if [ "$stat_count" -eq 3 ]; then
                echo "All containers are running fine"
            else
                echo "Something is wrong with the containers"
                sudo docker ps -a
                exit 1
            fi
			  '''
            }
        }
		

       
    }
}

