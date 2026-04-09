# Personal Info Encryption Demo

Spring Boot + AES-256-GCM + AWS KMS/Secrets Manager를 활용한
개인정보 암호화 샘플 프로젝트입니다.

## 📌 프로젝트 목적

개인정보(전화번호, 이메일 등) 저장 시 AES-256-GCM 암호화를 적용하고,
암호화 키를 AWS Secrets Manager / KMS로 안전하게 관리하는 방법을 실습합니다.

이 프로젝트는 아래 시리즈 아티클 중 3~4편의 실습 코드입니다.
- 1편: 비밀번호 저장, 어떤 알고리즘을 써야 할까? (개념)
- 2편: 개인정보는 왜 다르게 암호화해야 하는가 (개념)
- 3편: 그래서 키는 어디에 보관해야 하는가 (실습) ← 이 프로젝트
- 4편: Spring Boot + AWS KMS로 실제 구현해보기 (실습) ← 이 프로젝트

## 🛠 기술 스택

- Java 17
- Spring Boot 3.5.13
- Spring Data JPA
- H2 Database (로컬 실행용)
- AWS Secrets Manager
- AWS KMS

## 📁 프로젝트 구조
```
src
└── main
    └── java
        └── com.demo.encryptiondemo
            ├── domain
            │   └── user
            │       ├── entity
            │       ├── repository
            │       ├── service
            │       └── controller
            ├── encryption
            │   ├── AesGcmEncryptor.java
            │   └── KeyProvider.java
            └── config
                └── AwsConfig.java
```

## ⚙️ 로컬 실행 방법

### 1. 사전 요구사항
- Java 17 이상
- AWS 계정 (프리티어 가능)
- AWS CLI 설치 및 설정

### 2. AWS 설정
```bash
# AWS CLI 설치 후 자격증명 설정
aws configure
```

### 3. 환경변수 설정
```bash
export AWS_REGION=ap-northeast-2
export AWS_SECRET_NAME=encryption-demo/aes-key
```

### 4. 실행
```bash
./gradlew bootRun
```

## 🔐 암호화 방식

| 항목 | 내용 |
|---|---|
| 알고리즘 | AES-256-GCM |
| 키 길이 | 256bit |
| Nonce | 96bit (12바이트), 매 암호화마다 SecureRandom 생성 |
| 인증 태그 | 128bit (16바이트) |
| 키 관리 | AWS Secrets Manager / KMS |

## ⚠️ 주의사항

- 이 프로젝트는 학습 목적의 샘플 코드입니다.
- 실제 서비스 적용 시 키 관리 정책, 접근 제어 등 추가 검토가 필요합니다.
- AWS 비용이 발생할 수 있으니 실습 후 리소스를 삭제해주세요.

## 📚 참고 자료

- [NIST SP 800-38D - GCM 표준](https://csrc.nist.gov/publications/detail/sp/800-38d/final)
- [OWASP Cryptographic Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html)
- [AWS Secrets Manager 공식 문서](https://docs.aws.amazon.com/secretsmanager)
- [AWS KMS 공식 문서](https://docs.aws.amazon.com/kms)