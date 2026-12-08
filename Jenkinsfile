
stage('Docker Push') {
    steps {
        withCredentials([usernamePassword(
            credentialsId: 'dockerhub-credentials',
            usernameVariable: 'DH_USER',
            passwordVariable: 'DH_PASS'
        )]) {
            sh '''
                echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
                docker push "$IMAGE_NAME:$IMAGE_TAG"
                docker push "$IMAGE_NAME:latest"
            '''
        }
    }
}
