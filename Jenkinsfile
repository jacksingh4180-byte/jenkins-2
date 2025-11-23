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

        stage('Snyk SCA Scan & Quality Gate') {
            steps {
                script {
                    // Run Snyk scan and save JSON report
                    sh 'snyk test --file=pom.xml --json > snyk-sca-report.json || true'

                    // Parse JSON to enforce Quality Gate
                    def failBuild = false
                    if (fileExists('snyk-sca-report.json')) {
                        def report = readJSON file: 'snyk-sca-report.json'
                        report.vulnerabilities.each { vuln ->
                            if (['critical','high','medium'].contains(vuln.severity.toLowerCase())) {
                                failBuild = true
                            }
                        }
                        echo "Vulnerabilities detected: Critical/High/Medium = ${failBuild ? 'Yes' : 'No'}"
                    } else {
                        echo "No Snyk report found."
                    }

                    // Use catchError to fail build but continue pipeline
                    catchError(buildResult: 'FAILURE', stageResult: 'FAILURE') {
                        if (failBuild) {
                            error "Quality Gate Failed: Found Critical/High/Medium vulnerabilities"
                        }
                    }
                }
            }
        }

        stage('Upload Snyk Results to Dashboard') {
            steps {
                // Always run even if previous stage failed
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
            echo "Pipeline finished. Check archived reports for details."
        }
    }
}
