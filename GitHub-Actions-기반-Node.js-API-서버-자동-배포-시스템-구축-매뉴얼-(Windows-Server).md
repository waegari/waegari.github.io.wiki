# GitHub Actions 기반 Node.js API 서버 자동 배포 시스템 구축 매뉴얼 (Windows Server)

이 문서에서는 Windows Server 환경에서 NestJS 기반 API 서버를 GitHub Actions과 PM2를 활용하여 자동 배포하는 시스템을 구축하는 방법을 설명합니다.

---

## 1. 개요

### ✅ 목적
- `git push`만으로 서버에 최신 코드를 자동 배포하는 시스템 구축
- 반복적인 수동 배포 작업 제거 및 안정적인 서비스 운영 환경 구성

### ✅ 구성 요소
- GitHub (소스 관리 및 Actions 자동화)
- Windows Server (운영체제)
- GitHub Actions self-hosted runner
- Node.js (NestJS 프레임워크)
- PM2 (프로세스 관리 도구)
- NGINX (Reverse Proxy)

---

## 2. 사전 준비

### ✅ 필수 프로그램 설치
- [Node.js](https://nodejs.org/)(npm 포함)
- [Git](https://git-scm.com/)
- [PM2](https://pm2.keymetrics.io/): `npm install -g pm2`
- NGINX (Windows용)

### ✅ 프로젝트 구조 예시
```
D:\nodejs\your-api\
├── dist/
├── src/
├── ecosystem.config.js  # pm2 관련 설정
├── package.json # nestJS 관련 설정
└── ...
```

---

## 3. Windows에서 NGINX를 서비스로 등록하기

### ✅ NSSM 사용
- 시스템 재부팅 시에도 별도 조치 없이 웹서버가 자동 실행되도록 NGINX를 windows 서비스로 등록.
- NSSM(Non-Sucking Service Manager)을 활용할 수 있습니다.

### 📋 설치 및 등록 방법

1. [NSSM 다운로드](https://nssm.cc/download) 후 압축 해제
2. PowerShell 또는 CMD에서 다음 명령어 실행:

```powershell
nssm install nginx
```

3. GUI 창이 뜨면:
   - nginx가 `C:\nginx`에 설치되었다고 하면,
   - **Application Path**: `C:\nginx\nginx.exe`
   - **Startup directory**: `C:\nginx\conf` (nginx.conf가 있는 폴더)
   - **Service name**: `nginx`

4. [Install service] 클릭 → 성공 메시지 확인

5. 서비스 시작:
```powershell
nssm start nginx
```

6. 자동 시작 설정:
```powershell
sc config nginx start= auto
```

### ✅ 확인 방법
- `services.msc`를 실행해 목록에서 → nginx가 있는지 확인
- 재부팅 후에도 자동으로 nginx 실행됨

---

## 4. Windows 부팅 시 PM2 자동 실행 설정 (작업 스케줄러 이용)
작업 스케줄러를 사용해 PM2를 시스템 종료 이전 상태로 자동 복원 (Linux에서는 systemd 같은 init 시스템 사용)

### ✅ 사전 준비
- 먼저 애플리케이션을 `pm2 start ecosystem.config.js` 등으로 실행한 뒤, 다음 명령어로 현재 상태 저장:

```powershell
pm2 save
```
- 혹은 `ecosystem.config.js`의 스크립트에 `pm2 save` 명령어를 추가한 후 `pm2 start ecosystem.config.js` 실행

### ✅ 스크립트 파일 만들기
**경로 예시:** `D:\scripts\start-pm2.bat`

- 환경 변수 설정: Windows에서는 PM_HOME을 pm2가 설치된 경로로 설정해야 함(기본 경로는 `\etc`로, Linux용)
- 오류 발생 시 echo 명령어 등으로 log 파일 저장해 문제의 원인을 확인
- 스크립트 예:
```bat
@echo off
set PM2_HOME=C:\Users\Administrator\.pm2
cd C:\Users\Administrator
echo %DATE% %TIME% running pm2 resurrect >> pm2-resurrect.log
call pm2 resurrect >> pm2-resurrect.log 2>&1
```

### ✅ 작업 스케줄러에 등록
1. `작업 스케줄러 (taskschd.msc)` 실행
2. 새 작업 만들기:
   - **이름 예:** `PM2 Auto Start`
   - **트리거:** 컴퓨터 시작 시(단, 지연 시간 30~60초 추천: Windows 환경에서는 하드웨어 성능에 따라 '즉시 실행' 설정 시 작업 스케줄러가 정상 동작하지 않을 가능성 있음.)
   - **동작:**
     - 프로그램/스크립트: `D:\pm2-resurrect.bat`
     - 시작 위치: `C:\Users\Administrator` (pm2가 설치된 경로)
   - **일반 설정:**
     - "사용자의 로그온 여부와 관계없이 실행"
     - "가장 높은 권한으로 실행" 체크

### ✅ 확인 방법
- `pm2 list` 명령으로 서버 재부팅 후에도 프로세스가 유지되는지 확인

---

## 5. GitHub Actions Runner 설치 및 등록

### ✅ GitHub에서 runner 등록
1. repository owner로서 로그인 > Settings > Actions > Runners > "New self-hosted runner"
2. OS: Windows, Architecture: x64 선택
3. 관리자 권한 powershell에서 가이드에 따라 아래 명령어 실행:
- 단, 아래 스크립트는 2025.4.14. 기준. github에서 제공하는 가이드를 참고하세요(`New Self-hosted runner`버튼을 누르면 나타남)

```powershell
# 1. Create a folder under the drive root
mkdir D:\actions-runner && cd D:\actions-runner
# Download the latest runner package
Invoke-WebRequest -Uri https://github.com/actions/runner/releases/download/v2.323.0/actions-runner-win-x64-2.323.0.zip -OutFile actions-runner-win-x64-2.323.0.zip
# Optional: Validate the hash
if((Get-FileHash -Path actions-runner-win-x64-2.323.0.zip -Algorithm SHA256).Hash.ToUpper() -ne '해시 문자열'.ToUpper()){ throw 'Computed checksum did not match' }
# Extract the installer
Add-Type -AssemblyName System.IO.Compression.FileSystem ; [System.IO.Compression.ZipFile]::ExtractToDirectory("$PWD/actions-runner-win-x64-2.323.0.zip", "$PWD")

# 2. 등록
# Create the runner and start the configuration experience
./config.cmd --url https://github.com/your-org/your-repo --token <발급된_토큰>
# !!!이후 등록 절차에 따라 windows 서비스로 등록할 때 반드시 Administrator 등 관리자 계정으로 등록할 것!!!
```

### ✅ 서비스 실행 계정 권한 주의(Windows 환경에서 매우 중요)
- `.\Administrator`로 등록 시 "서비스로 로그온 허용" 권한 필요 (`secpol.msc`에서 설정)
- 또는 run.cmd 수동 실행 + 작업 스케줄러 사용 가능(비추천)

---

## 6. 배포 스크립트 작성 (`deploy.ps1`)

**경로 예시:** `D:\deploy\deploy.ps1`

```powershell
$projectPath = "D:\nodejs\your-api"

Write-Host "✅ 자동 배포 시작"
cd $projectPath

git fetch origin
git reset --hard origin/main

npm ci
npm run build

pm2 restart ecosystem.config.js
pm2 save

Write-Host "🚀 배포 완료"
```

---

## 7. GitHub Actions Workflow 설정 (`.github/workflows/deploy.yml`)

```yaml
name: Deploy to Windows Server

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: self-hosted

    steps:
    - name: Run deploy script
      shell: powershell
      run: |
        powershell.exe -ExecutionPolicy Bypass -File "D:\deploy\deploy.ps1"
```

---

## 8. 테스트 및 확인

### ✅ 테스트 방법
```bash
git add .
git commit -m "🚀 자동 배포 테스트"
git push origin main
```

### ✅ 확인 사항
- GitHub Actions → Actions 탭 → `✅ succeeded`
- 서버에서 `pm2 list`로 앱 정상 동작 확인
- API 호출 결과로 새 코드 반영 여부 확인

---