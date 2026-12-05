pipeline {
    agent any

    tools {
        go '1.22'
    }

    environment {
        PATH = "${env.PATH}:${HOME}/go/bin"
        GOMAXPROCS = '1'
        GOMEMLIMIT = '512MiB'
    }

    options {
        disableConcurrentBuilds(abortPrevious: true)
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timeout(time: 15, unit: 'MINUTES')
    }

    stages {
        stage('PR Validation to Main') {
            when {
                changeRequest target: 'main'
            }
            stages {
                stage('Checkout & Dependencies') {
                    steps {
                        checkout scm
                        sh 'go mod download'
                        sh 'go mod verify'
                    }
                }

                stage('Check gofmt') {
                    steps {
                        sh '''
                            UNFORMATTED=$(find . -path ./vendor -prune -o -name '*.go' -exec gofmt -l {} +)
                            if [ -n "$UNFORMATTED" ]; then
                                echo "File berikut belum di-format dengan gofmt:"
                                echo "$UNFORMATTED"
                                exit 1
                            fi
                        '''
                    }
                }

                stage('Unit Test') {
                    steps {
                        sh 'CGO_ENABLED=1 go test -p 1 -race -cover ./...'
                    }
                }

                stage('Install & Run gosec') {
                    steps {
                        sh '''
                            go install github.com/securego/gosec/v2/cmd/gosec@latest
                            gosec -exclude-dir=vendor ./...
                        '''
                    }
                }
            }
        }
    }

    post {
        always {
            cleanWs()
        }
        success {
            echo "PR #${env.CHANGE_ID} lolos seluruh validasi dan siap di-merge ke main."
        }
        failure {
            echo "PR #${env.CHANGE_ID} gagal validasi. Periksa log pada stage yang merah."
        }
    }
}