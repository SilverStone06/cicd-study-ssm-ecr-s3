# CI/CD Study With SSM, ECR, S3

애플리케이션 소스를 S3에서 내려받아 Docker 이미지를 빌드하고, ECR에 푸시한 뒤 Private EC2에 SSM으로 배포하는 파이프라인 리포지토리입니다.

## 워크플로우
- `fastapi-flow.yml`: S3에서 `fastapi-private` 다운로드 → ECR 빌드/푸시 → SSM 배포
- `nginx-flow.yml`: S3에서 `nginx-private` 다운로드 → ECR 빌드/푸시 → SSM 배포

## 필요 시크릿
- `AWS_ACCESS_KEY_ID`: 배포용 IAM 사용자의 액세스 키 ID
- `AWS_SECRET_ACCESS_KEY`: 배포용 IAM 사용자의 시크릿 액세스 키
- `AWS_REGION`: 리소스가 있는 AWS 리전
- `EC2_INSTANCE_ID`: 배포 대상 EC2 인스턴스 ID
- `ECR_REPOSITORY_FASTAPI`: FastAPI 이미지용 ECR 리포지토리 이름
- `ECR_REPOSITORY`: Nginx 이미지용 ECR 리포지토리 이름
- `S3_BUCKET_NAME`: 소스가 업로드된 S3 버킷 이름

## S3 폴더 구조 예시
- `s3://<bucket>/fastapi-private/`
- `s3://<bucket>/nginx-private/`\n



