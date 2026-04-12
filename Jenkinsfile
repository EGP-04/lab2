pipeline {

    agent any

    environment {

        DOCKER_USER = "emmanuelgoergep04"
        IMAGE_NAME = "wine-model-jenkins"
        ROLLNO = "2022bcs0104"
        NAME = "Emmanuel George P"
    }

    stages {

        stage('Clone Repository') {

            steps {

                git url: 'https://github.com/EGP-04/lab2.git',
                branch: 'main'
            }
        }


        stage('Install Dependencies') {

            steps {

                sh '''
                python3 -m venv venv
                . venv/bin/activate
                pip install --upgrade pip
                pip install -r requirements.txt
                '''
            }
        }


        stage('Train Model') {

            steps {

                sh '''
                . venv/bin/activate
                python scripts/train.py
                '''
            }
        }


        stage('Display Metrics') {

            steps {

                script {

                    def metrics = readFile('output/results/metrics.json')

                    echo "Model Metrics: ${metrics}"
                    echo "Name: ${NAME}"
                    echo "RollNo: ${ROLLNO}"
                }
            }
        }


        stage('Build Docker Image') {

            steps {

                sh '''
                docker build -t $DOCKER_USER/$IMAGE_NAME:latest .
                '''
            }
        }


        stage('Push Docker Image') {

            steps {

                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'USER',
                    passwordVariable: 'PASS'
                )]) {

                    sh '''
                    echo $PASS | docker login -u $USER --password-stdin
                    docker push $DOCKER_USER/$IMAGE_NAME:latest
                    '''
                }
            }
        }

    }

}