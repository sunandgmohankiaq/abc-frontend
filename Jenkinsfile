pipeline {
    agent any

    environment {
        AWS_DEFAULT_REGION = 'ap-south-1'
        S3_BUCKET = 'test-project-s3-ajay'
        CLOUDFRONT_DISTRIBUTION_ID = 'E3LITCJXB8T4TI'
    }

    stages {

        stage('clone frontend repo') {
            steps {
                git url: 'https://github.com/sunandgmohankiaq/abc-frontend.git',
                    branch: 'main',
                    credentialsId: 'github-credentials'
            }
        }

        stage('install & build') {
            steps {
                sh '''
                    npm install
                    npm run build
                '''
            }
        }

        stage('deploy to s3') {
            steps {
                withAWS(credentials: 'aws-cred-ajay',
                        region: 'ap-south-1') {
                    sh '''
                        echo "Uploading files to S3"

                        aws s3 sync build/ s3://${S3_BUCKET} --delete

                        echo "S3 deployment successful"
                    '''
                }
            }
        }

        stage('CloudFront Invalidation') {
            steps {
                withAWS(credentials: 'aws-cred-ajay',
                        region: 'ap-south-1') {
                    sh '''
                        echo "Invalidating CloudFront cache"

                        if [ -z "$CLOUDFRONT_DISTRIBUTION_ID" ]; then
                            echo "ERROR: CloudFront Distribution ID is missing"
                            exit 1
                        fi

                        aws cloudfront create-invalidation \
                        --distribution-id "$CLOUDFRONT_DISTRIBUTION_ID" \
                        --paths "/*"

                        echo "CloudFront invalidation successful"
                    '''
                }
            }
        }
    }
}
