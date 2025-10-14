# Jenkins Dockerfile
# Docker 공식 이미지 풀: docker pull jenkins/jenkins:lts
# Docker Hub: https://hub.docker.com/r/jenkins/jenkins
# Docker run
# docker run -d -p 8080:8080 -p 50000:50000 --name jenkins -v jenkins_home:/var/jenkins_home -v /var/run/docker.sock:/var/run/docker.sock jenkins/jenkins:lts
