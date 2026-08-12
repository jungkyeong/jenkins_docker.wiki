# 1. Jenkinse Hook 자동 배포
1. Jenkinsefile을 제작 및 소스 코드를 만들어놓는다. 

## 2. Jenkinse 설정
0. 사전 설치 및 시크릿 세팅 확인
- gitlab, harbor용 시크릿 추가
- 플러그인 (Manage Jenkins → Plugins)
```
Pipeline (기본 설치됨)
Git (기본 설치됨)
GitLab - GitLab Webhook 연동
NodeJS - NodeJS 빌드
Maven Integration - Maven 빌드
Docker Pipeline - Docker 빌드
Tools (Manage Jenkins → Tools)
Jenkinsfile에서 사용하는 이름과 일치해야 함:
```
```
Maven: Maven-3.9
NodeJS: NodeJS-20

설치 방법
Manage Jenkins → Plugins → Available plugins 에서 검색:

NodeJS Plugin

검색: NodeJS
설치 후 Manage Jenkins → Tools → NodeJS installations 추가
Name: NodeJS-20
Version: 20.x 선택
Maven Integration Plugin

검색: Maven Integration
설치 후 Manage Jenkins → Tools → Maven installations 추가
Name: Maven-3.9
Version: 3.9.x 선택
```

1. 새 Pipeline Job 생성
- New Item → Pipeline
- Job 이름: kds-lite-dev (또는 원하는 이름)

2. Pipeline 설정
- Definition: Pipeline script from SCM
- SCM: Git
- Repository URL: gwacheon/kds-lite Git URL
- Credentials: gitlab-qkms-one (또는 해당 credentials)
- Branch: */main
- Script Path: Jenkinsfile.dev

3. Build Triggers (자동 빌드)
- Build when a change is pushed to GitLab 체크
- 또는 Generic Webhook Trigger 사용
- [skip ci] 포함 커밋 무시 설정 필요

## 3. Gitlab에서 Webhook 등록
1. GitLab → kds/kds-lite 프로젝트 → Settings → Webhooks
추가:
URL: http://192.168.5.10:30643/project/kds-lite
Trigger:
✓ Push events
✓ Merge request events
SSL verification: 내부망이면 비활성화
Add webhook
등록 후 Test → Push events 눌러서 연결 확인하면 됩니다.

## 4. ArgoCD 설정
1. Auto-Sync 켜기
- UI에서
```
App Details → SYNC POLICY → Enable Auto-Sync ✅
                          → Enable Prune ✅
                          → Enable Self Heal ✅
```
