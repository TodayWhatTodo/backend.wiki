테스트로 검증된 API는 OpenAPI3을 따라서 문서를 제공하고 있습니다.
하지만 제공된 문서는 `YAML`형식이기 때문에 개발자 입장에서는 가독성이 좋지 않습니다.

그래서 Swagger서버를 통해서 문서를 깔끔하게 볼 수 있도록 환경을 구성했습니다.

# 1. 사전 준비

도커 컴포즈 파일을 통해서 swagger 서버를 손쉽게 구동할 수 있게 구성했기 때문에 `docker compose`를 설치가 필수적입니다.
도커 데스크탑을 설치하면 도커 컴포즈까지 설치가 되기 때문에 도커 데스크탑 설치를 권장드리며 도커 컴포즈를 자체 설치가 가능하다면 그것 역시 좋습니다.

# 2. Swagger 서버 가동하기

서버 가동에 필요한 순서는 다음과 같습니다. 

1. open api 문서 생성하기
2. docker compose를 사용하여 swagger 서버 구동하기

## 1. open api 문서 생성하기

해당 스크립트를 실행하면 프로젝트의 테스트 코드가 실행되고 성공시에 `{projectRoot}/build/api-spec/openapi3.yaml` 문서가 생성됩니다.
```
./gradlew openapi3
```

## 2. swagger 서버 구동하기
생성된 디렉토리의 `openapi3.yaml`을 swagger서버에 마운트하여 swagger 서버가 문서를 인식할 수 있도록 구성했습니다.
실행을 위해서는 `{projectRoot}/docs/docker-compose-swagger-ui.yaml` 도커 컴포즈 파일을 실행주시면 됩니다.
```
docker-compose up -f docker-compose-swagger-ui.yaml
```

# 3. API 문서보기
`localhost:8000`으로 접속하면 Swagger UI를 통해서 API 명세를 확인할 수 있습니다.

# Issue
해당 과정을 진행하면서 생기는 오류는 Isuues에 등록하거나 연락을 주시면 확인 후 오류를 수정하거나 문서를 고도화하여 문서를 볼 수 있도록 조치를 취하겠습니다.
