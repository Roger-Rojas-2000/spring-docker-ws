pipeline {
    agent { label 'aws' }
    environment {
        VM_USER = "jenkins"
        VM_HOST = "3.21.34.203"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build & Test') {
            steps {
                sh 'mvn -B clean package'
            }
        }

        stage('Deploy with Docker') {
            steps {
                script {
                    // Usa la llave SSH registrada en Jenkins (ID: vm-ssh-key)
                    sshagent (credentials: ['vm-ssh-key']) {
                        // Limpiar carpeta en la VM
                        sh """
                            ssh -o StrictHostKeyChecking=no $VM_USER@$VM_HOST 'rm -rf /tmp/app'
                        """

                        // Subir proyecto a la VM
                        sh """
                            scp -o StrictHostKeyChecking=no -r . $VM_USER@$VM_HOST:/tmp/app
                        """

                        // Desplegar usando docker-compose
                        sh """
                            ssh -o StrictHostKeyChecking=no $VM_USER@$VM_HOST 'cd /tmp/app && docker-compose down || true && docker-compose up -d --build'
                        """
                    }
                }
            }
        }
    }

    post {
        always {
            junit '**/target/surefire-reports/*.xml'
            archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
        }
    }
}