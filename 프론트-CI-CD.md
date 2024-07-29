부실한 내용을 요청하면 업데이트 하겠습니다. 

# self-hosted runner로 EC2에 CI/CD 구축하기

- EC2를 self-hosted runner로 사용할 수 있는 세팅을 해야 한다. 
- 현재는 dev EC2를 러너로 사용하고 있다. 


# EC2를 사용하여 S3로 정적 파일 업로드 방법

- EC2에서 S3로 접근할 수 있는 권한이 부여되어야 한다. 
- 우테코에서는 IAM role: ec2-project을 제공한다. 
- 정적 파일이 EC2에 준비되어야 한다. 
- S3 버킷이 생성되어 있어야 한다. 

1. EC2 IAM에 `ec2-project`를 추가한다. 
  - [EC2 인스턴스 접근] - [작업] - [보안] - [IAM 역할 수정] - [`ec2-project` 추가]
  - dev 인스턴스에 이미 세팅한 상태
2. EC2에 SSH를 사용하여 내부에 접근한다. 
3. AWS CLI를 설치한다. 설치는 [여기](https://docs.aws.amazon.com/ko_kr/cli/latest/userguide/getting-started-install.html)를 참고한다.  
3-1. S3에 접근할 수 있는 권한을 EC2에 설정했다면, `config`를 통해서 계정 설정을 하지 않는다. 
4. 쉘에 `aws s3 ls`를 입력했을 때, EC2에서 S3에 접근가능한지 확인할 수 있다. 뜨지 않는다면 권한이 없는 것이다. 
  - 참고 이미지
  <img width="549" alt="image" src="https://github.com/user-attachments/assets/9c912313-9d7c-4552-8025-d5991c5331e5">

5. `aws s3 cp {EC2 폴더 경로} {S3 폴더 경로}`를 입력하여 EC2에 있는 정적 파일을 S3에 업로드한다. 
5-1. 경로를 잘못 지정하여 다른 팀 정적 파일을 덮어쓰지 않도록 주의한다. 
