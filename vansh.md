on:
  push:
    branches:
      - dev-new
      - qa
      - production
 
env:
  ECR_REGISTRY: 401003852533.dkr.ecr.us-east-1.amazonaws.com
  ECR_REPOSITORY: az-us-commercialit-boce
  AWS_REGION: us-east-1
 
jobs:
  deploy-backend:
    runs-on: ubuntu-latest
    permissions:
      id-token: 'write'
      contents: 'read'
 
    steps:
    - uses: actions/checkout@v4
 
    - name: Set environment based on branch
      id: set-env
      run: |
        if [[ "${GITHUB_REF}" == "refs/heads/dev-new" ]]; then
          echo "EKS_CLUSTER_NAME=az-us-comit-boce-dev-01" >> $GITHUB_ENV
          echo "DEPLOY_DIR=eks/dev" >> $GITHUB_ENV
          echo "SPRING_PROFILES_ACTIVE=dev" >> $GITHUB_ENV
        elif [[ "${GITHUB_REF}" == "refs/heads/qa" ]]; then
          echo "EKS_CLUSTER_NAME=az-us-comit-boce-qa-01" >> $GITHUB_ENV
          echo "DEPLOY_DIR=eks/qa" >> $GITHUB_ENV
          echo "SPRING_PROFILES_ACTIVE=qa" >> $GITHUB_ENV
        elif [[ "${GITHUB_REF}" == "refs/heads/production" ]]; then
          echo "EKS_CLUSTER_NAME=az-us-comit-boce-prd-01" >> $GITHUB_ENV
          echo "DEPLOY_DIR=eks/prod" >> $GITHUB_ENV
          echo "SPRING_PROFILES_ACTIVE=production" >> $GITHUB_ENV
        else
          echo "SPRING_PROFILES_ACTIVE=local_dev" >> $GITHUB_ENV
        fi
 
    - name: Configure AWS Credentials
      uses: aws-actions/configure-aws-credentials@v4
      with:
        aws-region: us-east-1
        role-to-assume: ${{ github.ref == 'refs/heads/dev-new' && secrets.AWS_IAM_ROLE_GITHUB_DEV || github.ref == 'refs/heads/qa' && secrets.AWS_IAM_ROLE_GITHUB_QA || github.ref == 'refs/heads/production' && secrets.AWS_IAM_ROLE_GITHUB_PROD }}
        role-session-name: oidc-assume-role
        audience: sts.amazonaws.com
 
    - name: Print assumed IAM role
      run: |
        assumed_role_message=$(aws sts get-caller-identity)
        echo "Assumed IAM role: $(echo "$assumed_role_message" | jq -r '.Arn')"
 
    - name: Generate image tag
      id: image-tag
      run: echo "::set-output name=IMAGE_TAG::$(date '+%d.%m.%Y.%H.%M.%S')"
 
    - name: Log in to AWS ECR
      id: login-ecr
      uses: aws-actions/amazon-ecr-login@v2
      with:
        registry: ${{ env.ECR_REGISTRY }}
 
    - uses: actions/setup-java@v4
      with:
        distribution: temurin
        java-version: 17
 
    - name: Setup Gradle
      uses: gradle/actions/setup-gradle@v3
 
    - name: Build with Gradle
      run: |
        chmod +x gradlew
        ./gradlew build
 
    - name: Build, tag, and push for admin-service
      run: |
        cd admin-service/
        docker build -t admin-service:latest .
        docker tag admin-service:latest "$ECR_REGISTRY/$ECR_REPOSITORY:admin-service-${{ github.ref_name }}-${{ steps.image-tag.outputs.IMAGE_TAG }}"
        docker push "$ECR_REGISTRY/$ECR_REPOSITORY:admin-service-${{ github.ref_name }}-${{ steps.image-tag.outputs.IMAGE_TAG }}"
 
    - name: Build, tag, and push for qliksense-service
      run: |
        cd qliksense-service/
        docker build -t qliksense-service:latest .
        docker tag qliksense-service:latest "$ECR_REGISTRY/$ECR_REPOSITORY:qliksense-service-${{ github.ref_name }}-${{ steps.image-tag.outputs.IMAGE_TAG }}"
        docker push "$ECR_REGISTRY/$ECR_REPOSITORY:qliksense-service-${{ github.ref_name }}-${{ steps.image-tag.outputs.IMAGE_TAG }}"
 
    - name: Build, tag, and push for sharepoint-service
      run: |
        cd sharepoint-service/
        docker build -t sharepoint-service:latest .
        docker tag sharepoint-service:latest "$ECR_REGISTRY/$ECR_REPOSITORY:sharepoint-service-${{ github.ref_name }}-${{ steps.image-tag.outputs.IMAGE_TAG }}"
        docker push "$ECR_REGISTRY/$ECR_REPOSITORY:sharepoint-service-${{ github.ref_name }}-${{ steps.image-tag.outputs.IMAGE_TAG }}"
 
    - name: Build, tag, and push for eureka-server
      run: |
        cd eureka-server/
        docker build -t eureka-server:latest .
        docker tag eureka-server:latest "$ECR_REGISTRY/$ECR_REPOSITORY:eureka-server-${{ github.ref_name }}-${{ steps.image-tag.outputs.IMAGE_TAG }}"
        docker push "$ECR_REGISTRY/$ECR_REPOSITORY:eureka-server-${{ github.ref_name }}-${{ steps.image-tag.outputs.IMAGE_TAG }}"
 
    - name: Build, tag, and push for gateway
      run: |
        cd gateway/
        docker build -t gateway:latest .
        docker tag gateway:latest "$ECR_REGISTRY/$ECR_REPOSITORY:gateway-${{ github.ref_name }}-${{ steps.image-tag.outputs.IMAGE_TAG }}"
        docker push "$ECR_REGISTRY/$ECR_REPOSITORY:gateway-${{ github.ref_name }}-${{ steps.image-tag.outputs.IMAGE_TAG }}"
 
    - name: Update images version in k8s manifests resources and commit changes
      run: |
        ADMIN_IMAGE_TAG=admin-service-${{ github.ref_name }}-${{ steps.image-tag.outputs.IMAGE_TAG }}
        echo -e "Current ${DEPLOY_DIR}/admin-service.yaml\n$(cat ${DEPLOY_DIR}/admin-service.yaml)"
        sed -i -E 's_(401003852533.dkr.ecr.us-east-1.amazonaws.com/az-us-commercialit-boce:)([^"]*)_\1'${ADMIN_IMAGE_TAG}'_' ${DEPLOY_DIR}/admin-service.yaml
        echo -e "Updated ${DEPLOY_DIR}/admin-service.yaml\n$(cat ${DEPLOY_DIR}/admin-service.yaml)"
 
        QLIKSENSE_IMAGE_TAG=qliksense-service-${{ github.ref_name }}-${{ steps.image-tag.outputs.IMAGE_TAG }}
        echo -e "Current ${DEPLOY_DIR}/qliksense-service.yaml\n$(cat ${DEPLOY_DIR}/qliksense-service.yaml)"
        sed -i -E 's_(401003852533.dkr.ecr.us-east-1.amazonaws.com/az-us-commercialit-boce:)([^"]*)_\1'${QLIKSENSE_IMAGE_TAG}'_' ${DEPLOY_DIR}/qliksense-service.yaml
        echo -e "Updated ${DEPLOY_DIR}/qliksense-service.yaml\n$(cat ${DEPLOY_DIR}/qliksense-service.yaml)"
 
        SHAREPOINT_IMAGE_TAG=sharepoint-service-${{ github.ref_name }}-${{ steps.image-tag.outputs.IMAGE_TAG }}
        echo -e "Current ${DEPLOY_DIR}/sharepoint-service.yaml\n$(cat ${DEPLOY_DIR}/sharepoint-service.yaml)"
        sed -i -E 's_(401003852533.dkr.ecr.us-east-1.amazonaws.com/az-us-commercialit-boce:)([^"]*)_\1'${SHAREPOINT_IMAGE_TAG}'_' ${DEPLOY_DIR}/sharepoint-service.yaml
        echo -e "Updated ${DEPLOY_DIR}/sharepoint-service.yaml\n$(cat ${DEPLOY_DIR}/sharepoint-service.yaml)"
 
        EUREKA_IMAGE_TAG=eureka-server-${{ github.ref_name }}-${{ steps.image-tag.outputs.IMAGE_TAG }}
        echo -e "Current ${DEPLOY_DIR}/eureka-server.yaml\n$(cat ${DEPLOY_DIR}/eureka-server.yaml)"
        sed -i -E 's_(401003852533.dkr.ecr.us-east-1.amazonaws.com/az-us-commercialit-boce:)([^"]*)_\1'${EUREKA_IMAGE_TAG}'_' ${DEPLOY_DIR}/eureka-server.yaml
        echo -e "Updated ${DEPLOY_DIR}/eureka-server.yaml\n$(cat ${DEPLOY_DIR}/eureka-server.yaml)"
 
        GATEWAY_IMAGE_TAG=gateway-${{ github.ref_name }}-${{ steps.image-tag.outputs.IMAGE_TAG }}
        echo -e "Current ${DEPLOY_DIR}/gateway.yaml\n$(cat ${DEPLOY_DIR}/gateway.yaml)"
        sed -i -E 's_(401003852533.dkr.ecr.us-east-1.amazonaws.com/az-us-commercialit-boce:)([^"]*)_\1'${GATEWAY_IMAGE_TAG}'_' ${DEPLOY_DIR}/gateway.yaml
        echo -e "Updated ${DEPLOY_DIR}/gateway.yaml\n$(cat ${DEPLOY_DIR}/gateway.yaml)"
 
 
    - name: Update kube config
      run: aws eks update-kubeconfig --name $EKS_CLUSTER_NAME --region $AWS_REGION
 
    - name: Deploy to EKS
      run: |
        cd $DEPLOY_DIR
        kubectl apply -f eureka-server.yaml
        sleep 70
        kubectl apply -f gateway.yaml
        sleep 60
        kubectl apply -f admin-service.yaml
        kubectl apply -f qliksense-service.yaml
        kubectl apply -f sharepoint-service.yaml
