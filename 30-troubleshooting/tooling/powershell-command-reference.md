---
created: 2026-06-04
tags:
  - TFTgogo
  - 터미널
  - PowerShell
  - 명령어
  - 연습
---

# 터미널 명령어 사전

이 파일은 터미널에서 나온 명령어를 나중에 응용해서 연습하기 위한 정리 노트다.

## 읽는 순서

명령어를 볼 때는 아래 순서로 본다.

1. 이 명령어가 무엇을 하려는지
2. 명령어 이름이 무슨 뜻인지
3. 옵션이 각각 무슨 뜻인지
4. 출력 결과를 어떻게 읽는지
5. 다음에 어떤 행동을 해야 하는지

---

## cd

```powershell
cd C:\study\TFTgogo\frontend
```

뜻:

- `cd` = change directory
- 현재 터미널 위치를 다른 폴더로 이동한다.

결과:

```powershell
PS C:\study\TFTgogo\frontend>
```

이렇게 앞 경로가 바뀌면 이동 성공이다.

주의:

- PowerShell에서 `cd C`는 `C:\Users\{user}\C`라는 폴더로 가라는 뜻이 되어 실패할 수 있다.
- 드라이브 루트로 가려면 `cd C:\`처럼 쓴다.

---

## npm.cmd run dev

```powershell
npm.cmd run dev
```

뜻:

- 프론트 개발 서버를 실행한다.

각 부분:

- `npm.cmd` = Windows에서 npm을 실행하는 명령어
- `run` = package.json에 정의된 스크립트를 실행
- `dev` = package.json의 `dev` 스크립트 이름

성공 예:

```text
VITE v5.4.21 ready
Local: http://127.0.0.1:5173/
```

실패 예:

```text
Port 5173 is already in use
```

뜻:

- 5173 포트를 이미 다른 프로세스가 사용 중이다.
- 보통 Vite dev 서버가 이미 켜져 있다는 뜻이다.

---

## netstat

```powershell
netstat -ano | findstr :5173
```

뜻:

- 5173 포트를 사용 중인 네트워크 연결을 찾아서 보여준다.

각 부분:

- `netstat` = network statistics
- 네트워크 연결 상태를 보여주는 명령어
- `-a` = all, 모든 연결과 대기 포트 표시
- `-n` = numeric, 주소와 포트를 숫자로 표시
- `-o` = owning process id, 해당 연결을 가진 PID 표시
- `|` = 앞 명령어 결과를 뒤 명령어로 넘김
- `findstr` = find string, 문자열 검색
- `:5173` = 5173 포트가 들어간 줄만 보기

결과 예:

```text
TCP  127.0.0.1:5173   0.0.0.0:0          LISTENING    47512
TCP  127.0.0.1:5173   127.0.0.1:61414    ESTABLISHED  47512
TCP  127.0.0.1:61414  127.0.0.1:5173     ESTABLISHED  12036
```

읽는 법:

- `TCP` = 웹 요청을 안정적으로 주고받기 위한 통신 방식
- `127.0.0.1` = 내 컴퓨터 자신, localhost와 거의 같은 의미
- `5173` = Vite 프론트 dev 서버 포트
- `61414` = 브라우저가 잠깐 사용하는 임시 포트
- `LISTENING` = 서버가 포트를 열고 요청을 기다리는 중
- `ESTABLISHED` = 브라우저와 서버가 실제로 연결된 중
- 맨 오른쪽 숫자 = PID, 프로세스 번호

---

## tasklist

```powershell
tasklist /FI "PID eq 47512"
```

뜻:

- PID가 47512인 실행 중인 프로그램을 찾는다.

각 부분:

- `tasklist` = 실행 중인 프로세스 목록 보기
- `/FI` = filter, 조건으로 걸러보기
- `"PID eq 47512"` = PID가 47512와 같은 것만 보기

결과 예:

```text
Image Name   PID
node.exe     47512
```

읽는 법:

- `node.exe`면 Vite dev 서버 같은 Node 기반 프로세스일 가능성이 높다.
- `firefox.exe`면 Firefox 브라우저 프로세스다.

---

## taskkill

```powershell
taskkill /PID 47512 /F
```

뜻:

- PID 47512 프로세스를 강제로 종료한다.

각 부분:

- `taskkill` = 실행 중인 프로세스를 종료하는 명령어
- `/PID` = Process ID, 종료할 프로세스 번호 지정
- `47512` = 종료할 프로세스 번호
- `/F` = force, 강제 종료

주의:

- 어떤 프로세스인지 `tasklist`로 확인하고 종료하는 게 좋다.

---

## gradlew.bat bootRun

```powershell
.\gradlew.bat bootRun
```

뜻:

- 백엔드 Spring Boot 서버를 실행한다.

각 부분:

- `.\` = 현재 폴더의 파일 실행
- `gradlew.bat` = Windows용 Gradle Wrapper
- `bootRun` = Spring Boot 앱 실행 작업

성공 예:

```text
Tomcat started on port 8080
Started TftgogoApplication
```

실패 시:

- 로그 아래쪽의 `Caused by`를 먼저 본다.
- 여러 개 있으면 가장 마지막 `Caused by`가 진짜 원인에 가까운 경우가 많다.

---

## findstr

```powershell
.\gradlew.bat bootRun 2>&1 | findstr /C:"Caused by"
```

뜻:

- `bootRun` 로그 중에서 `Caused by`가 들어간 줄만 보여준다.

각 부분:

- `.\gradlew.bat` = 현재 폴더의 Gradle Wrapper
- `bootRun` = Spring Boot 서버 실행
- `2>&1` = 에러 로그도 일반 로그와 합쳐서 검색되게 함
- `|` = 앞 명령어 결과를 뒤 명령어로 넘김
- `findstr` = find string, 문자열 검색
- `/C:"Caused by"` = 공백 포함 문장 `Caused by`를 그대로 검색

결과 예:

```text
Caused by: org.springframework.boot.web.server.WebServerException: Unable to start embedded Tomcat
Caused by: org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'adminTokenFilter'
Caused by: java.lang.IllegalArgumentException: Could not resolve placeholder 'admin.secret-token'
```

읽는 법:

- 아래에서 위로 읽는다.
- 이번 경우 진짜 원인은 `admin.secret-token` 설정값을 못 찾은 것이다.

---

## rg

```powershell
rg -n "admin.secret-token" src
```

뜻:

- `src` 폴더 안에서 `admin.secret-token` 문자열이 어디 있는지 검색한다.

각 부분:

- `rg` = ripgrep
- 빠른 문자열 검색 명령어
- `-n` = line number, 줄 번호 표시
- `"admin.secret-token"` = 찾을 문자열
- `src` = 검색할 폴더

현재 문제:

```text
rg : 'rg' 용어가 cmdlet... 이름으로 인식되지 않습니다.
```

뜻:

- 현재 PowerShell에서 `rg` 명령어를 찾을 수 없다.
- ripgrep이 설치되어 있지 않거나 PATH에 등록되어 있지 않다.

대체 명령어:

```powershell
Select-String -Path "src\**\*" -Pattern "admin.secret-token" -Recurse
```

뜻:

- PowerShell 기본 명령어로 파일 내용에서 문자열을 검색한다.

각 부분:

- `Select-String` = 파일 내용에서 문자열 검색
- `-Path "src\**\*"` = src 아래 파일들을 대상으로 검색
- `-Pattern "admin.secret-token"` = 찾을 문자열
- `-Recurse` = 하위 폴더까지 반복 검색

주의:

- PowerShell 버전에 따라 `-Recurse` 조합이 다르게 동작할 수 있다.
- 안 되면 아래 명령어를 쓴다.

```powershell
Get-ChildItem -Path src -Recurse -File | Select-String -Pattern "admin.secret-token"
```

각 부분:

- `Get-ChildItem` = 폴더/파일 목록 가져오기
- `-Path src` = src 폴더 대상
- `-Recurse` = 하위 폴더까지
- `-File` = 파일만
- `|` = 앞 결과를 뒤 명령어로 넘김
- `Select-String` = 파일 내용에서 문자열 검색
