### 공식 이미지 사용법
* Jenkins Dockerfile
* Docker 공식 이미지 풀: docker pull jenkins/jenkins:lts
* Docker Hub: https://hub.docker.com/r/jenkins/jenkins
* Docker run
* docker run -d -p 8080:8080 -p 50000:50000 --name jenkins -v jenkins_home:/var/jenkins_home -v /var/run/docker.sock:/var/run/docker.sock jenkins/jenkins:lts


### 사전 세팅 사항

1. Ubuntu 내에 git이라는 이름의 계정 생성
* sudo adduser git
2. 폴더 생성 후 접근
*  mkdir -p /home/git/data/jenkins/ssl
* cd /home/git/data/jenkins/ssl
3. Self sign 인증서 생성
* keytool -genkeypair -alias jenkins -keyalg RSA -keystore jenkins_keystore.p12 -storetype PKCS12 -storepass jenkins1234 -keypass jenkins1234 -validity 3650 -keysize 2048 -dname "CN=192.168.0.12, OU=Dev, O=Company, L=Seoul, ST=your_state, C=KR"
(만약 실패 시에 jdk 설치 필요: sudo apt install -y openjdk-17-jre-headless)
4. 권한 허용
* sudo chown -R 1000:1000 /home/git/data/jenkins/data
* sudo chown -R 1000:1000 /home/git/data/jenkins/ssl

### docker compose 파일 수정 인자
* PC의 환경을 확인하여 다음과 같은 인자 수정
* hostname: PC IP
* httpsKeyStorePassword: 위에서 생성한 keytool용 인증서와 같은 비밀번호 
* shm_size: 컨테이너 크기
* 


### Docker 실행
0. 실행 전 포트 확인
* sudo netstat -tlnp | grep :7643
* sudo netstat -tlnp | grep :7650

1. 백그라운드 실행 
* docker-compose up -d
2. 컨테이너 시작
* docker start jenkins
3. 컨테이너 중지
* docker stop jenkins
4. 컨테이너 삭제
* docker-compose down

5. 잘 안된다 싶으면 로그 확인
* docker logs -f jenkins


