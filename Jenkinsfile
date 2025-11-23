pipeline {
    agent any

    tools {
        maven 'maven'   // Name from Global Tool Config
    }

    environment {
        SNYK_TOKEN = credentials('snyk-token')   // Secret text credential
    }

    stages {

        stage('Build') {
            steps {
                sh 'mvn -version'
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

        stage('Snyk SCA Scan') {
            steps {
                script {
                    // Run Snyk scan and save JSON report
                    sh 'snyk test --file=pom.xml --json > snyk-sca-report.json || true'

                    // Parse JSON and check severity counts
                    def report = readJSON file: 'snyk-sca-report.json'
                    def failBuild = false

                    report.vulnerabilities.each { vuln ->
                        if (['critical', 'high', 'medium'].contains(vuln.severity.toLowerCase())) {
                            failBuild = true
                        }
                    }

                    if (failBuild) {
                        error "Build failed due to vulnerabilities with severity Critical, High, or Medium"
                    }
                }
            }
        }

        stage('Upload Snyk Results to Dashboard') {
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
}
