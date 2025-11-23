pipeline {
    agent any

    tools {
        maven 'maven'
    }

    environment {
        SNYK_TOKEN = credentials('snyk-token')
    }

    stages {

        stage('Checkout') {
            steps {
                // Multibranch pipeline automatically checks out the right branch/PR
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Install Snyk CLI') {
            steps {
                sh '''
                    curl -sL https://static.snyk.io/cli/latest/snyk-linux -o snyk
                    chmod +x snyk
                    mv snyk /usr/local/bin/snyk
                '''
            }
        }

        stage('Authenticate Snyk') {
            steps {
                sh 'snyk auth $SNYK_TOKEN'
            }
        }

        stage('Snyk Scan & Quality Gate') {
            steps {
                script {
                    sh 'snyk test --file=pom.xml --json > snyk-sca-report.json || true'

                    def failBuild = false
                    if (fileExists('snyk-sca-report.json')) {
                        def report = readJSON file: 'snyk-sca-report.json'
                        report.vulnerabilities.each { vuln ->
                            if (['critical','high','medium'].contains(vuln.severity.toLowerCase())) {
                                failBuild = true
                            }
                        }
                        echo "Critical/High/Medium vulnerabilities: ${failBuild ? 'Found' : 'None'}"
                    }

                    catchError(buildResult: 'FAILURE', stageResult: 'FAILURE') {
                        if (failBuild) {
                            error "Quality Gate Failed: Found Critical/High/Medium vulnerabilities"
                        }
                    }
                }
            }
        }

        stage('Upload Snyk Results') {
            steps {
                sh 'snyk monitor --file=pom.xml || true'
            }
        }

        stage('Archive Reports') {
            steps {
                archiveArtifacts artifacts: 'snyk-sca-report.json', onlyIfSuccessful: false
            }
        }
    }

    post {
        always {
            echo "Pipeline completed. Check reports for details."
        }
    }
}
