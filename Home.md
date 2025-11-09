### 공식 이미지 사용법
* Jenkins Dockerfile
* Docker 공식 이미지 풀: docker pull jenkins/jenkins:lts
* Docker Hub: https://hub.docker.com/r/jenkins/jenkins
* Docker run
* docker run -d -p 8080:8080 -p 50000:50000 --name jenkins -v jenkins_home:/var/jenkins_home -v /var/run/docker.sock:/var/run/docker.sock jenkins/jenkins:lts


### 사전 세팅 사항

1. Ubuntu 내에 git이라는 이름의 계정 생성
> sudo adduser git
2. 폴더 생성 후 접근
>  mkdir -p /home/git/data/jenkins/ssl

> cd /home/git/data/jenkins/ssl
3. Self sign 인증서 생성
> keytool -genkeypair -alias jenkins -keyalg RSA -keystore jenkins_keystore.p12 -storetype PKCS12 -storepass jenkins1234 -keypass jenkins1234 -validity 3650 -keysize 2048 -dname "CN=192.168.0.12, OU=Dev, O=Company, L=Seoul, ST=your_state, C=KR"
(만약 실패 시에 jdk 설치 필요: sudo apt install -y openjdk-17-jre-headless)
4. 권한 허용
> sudo chown -R 1000:1000 /home/git/data/jenkins/data

> sudo chown -R 1000:1000 /home/git/data/jenkins/ssl

### docker compose 파일 수정 인자
* PC의 환경을 확인하여 다음과 같은 인자 수정
* hostname: PC IP
* httpsKeyStorePassword: 위에서 생성한 keytool용 인증서와 같은 비밀번호 
* shm_size: 컨테이너 크기


### Docker 실행
0. 실행 전 포트 확인
> sudo netstat -tlnp | grep :7643
> sudo netstat -tlnp | grep :7650

1. 백그라운드 실행 
> docker-compose up -d
2. 컨테이너 시작
> docker start jenkins
3. 컨테이너 중지
> docker stop jenkins
4. 컨테이너 삭제
> sudo docker compose down -v

5. 잘 안된다 싶으면 로그 확인
> docker logs -f jenkins

### Web 접근 후 초기 설정
1. Docker에서 생성한 URL로 접속
2. 초기 비밀번호 확인 후 페이지 접속 
> docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
* 거기서 나오는 문자 긁어서 붙여넣기
3. 초기 설치
* Install suggested plugins 클릭하여 설치
* (왼쪽의 "추천 플러그인 설치" 버튼을 수행하면 초기에 요구하는 기본 플러그인들을 설치, 아니면 필요한 플러그인만 선택하여 설치하고자 할 때는 오른쪽 버튼 클릭하여
  알아서 입맛에 맞게 선택 후 설치)
4. 초기 관리자 계정 등록
5. URL 등록

### Jenkins의 Docker 권한 열어주기
* Docker 연결 필요 시 Jenkins의 Docker 소캣 바인딩 권한을 열어줘야 함 
> docker exec -u root -it jenkins bash

> chmod 666 /var/run/docker.sock

> exit







