pipeline {
    agent any

    environment {
        AWS_DEFAULT_REGION = 'ap-south-1'
        S3_BUCKET = 'test-project-s3-ajay'
        CLOUDFRONT_DISTRIBUTION_ID = 'E3LITCJXB8T4TI'
    }

    stages {
        stage ('clone frontend repo') {
            steps {
              git url:'https://github.com/sunandgmohankiaq/abc-frontend.git',branch:'main',credentialsId:'github-credentials'
            }
        }
        stage ('install & build') {
            steps {
                sh '''
                npm install
                npm run build
                '''
            }
        }
        stage ('deploy to s3') {
            steps {
                withAWS(credentials: 'aws-cred-ajay',region:'ap-south-1') {
                    sh '''
                    echo "uploading to s3"
                    aws s3 sync build/ s3://$S3_BUCKET --delete
                    
                    echo "invalidating cloudfront cache"
                    aws cloudfront create-invalidation --distribution-id $CLOUDFRONT_DISTRiBUTION_ID --paths "/*"
                    '''
                }
            }
        }
    }
}
