pipeline {
    agent any

    tools {
        go '1.22'
    }

    environment {
        // Memastikan binary dari 'go install' (gosec & staticcheck) terbaca oleh shell
        PATH = "${env.PATH}:${env.HOME}/go/bin"
    }

    options {
        // Batalkan build PR sebelumnya jika ada commit baru masuk ke PR yang sama
        disableConcurrentBuilds(abortPrevious: true)
        // Simpan maksimal 10 riwayat build terakhir agar storage server tidak penuh
        buildDiscarder(logRotator(numToKeepStr: '10'))
        // Batasi waktu maksimal eksekusi agar pipeline tidak menggantung
        timeout(time: 15, unit: 'MINUTES')
    }

    stages {
        stage('PR Validation to Main') {
            when {
                // Gatekeeper: hanya eksekusi jika pemicunya adalah PR menuju branch 'main'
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

                stage('CI Checks (Parallel)') {
                    // Segera hentikan semua cabang paralel jika salah satu tahap gagal
                    failFast true

                    parallel {
                        // CABANG 1: Pengujian & Keamanan
                        stage('Tests & Security') {
                            stages {
                                stage('Unit Test') {
                                    steps {
                                        sh 'CGO_ENABLED=1 go test -race -cover ./...'
                                    }
                                }
                                stage('Install gosec') {
                                    steps {
                                        sh 'go install github.com/securego/gosec/v2/cmd/gosec@latest'
                                    }
                                }
                                stage('Run gosec') {
                                    steps {
                                        sh 'gosec ./...'
                                    }
                                }
                            }
                        }

                        // CABANG 2: Kualitas & Gaya Kode
                        stage('Style & Linter') {
                            stages {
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
                                stage('Install staticcheck') {
                                    steps {
                                        sh 'go install honnef.co/go/tools/cmd/staticcheck@latest'
                                    }
                                }
                                stage('Run staticcheck') {
                                    steps {
                                        sh 'staticcheck ./...'
                                    }
                                }
                            }
                        }
                    }
                }
            }
        }
    }

    post {
        always {
            // Bersihkan workspace setelah selesai agar build berikutnya selalu bersih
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
