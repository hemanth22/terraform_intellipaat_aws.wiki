Welcome to the terraform_intellipaat_aws wiki!

```
node {
    stage('Initialize provider plugins'){
        dir('terraform_intellipaat_aws') {
            sh 'terraform init'
        }
    }
    stage('Get Plan'){
        dir('terraform_intellipaat_aws') {
            withCredentials([[$class: 'AmazonWebServicesCredentialsBinding', accessKeyVariable: 'AWS_ACCESS_KEY_ID', credentialsId: 'bitroid', secretKeyVariable: 'AWS_SECRET_ACCESS_KEY']]) {
                sh 'terraform plan'
            }
        }
    }
}
```