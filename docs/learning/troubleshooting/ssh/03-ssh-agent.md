# 제3단원, SSH Agent

### 3.1 학습 목표

- SSH Agent의 정의와 사용 목적
- SSH Agent와 SSH Client 관계
- SSH Agent의 개인키 관리 방식
- SSH Agent를 활용한 공개키 인증 과정
- `ssh-agent`와 `ssh-add` 명령어의 차이
- SSH Agent의 생명주기와 보안 특성
- 머찌계 프로젝트에서 발생한 문제와의 연관성

<br>

### 3.2 SSH Agent

**SSH Agent**는 SSH 공개키 기반 인증에 필요한 **개인키를 메모리에 관리**하고, **SSH Client의 요청에 따라 전자서명을 생성**하는 **백그라운드 프로세스**

Agent : 특정 작업을 대신 수행해주는 주체

**SSH Client가** 직접 개인키를 읽고 전자서명을 생성하는 대신 **SSH Agent에게 전자서명 생성을 요청**하는 구조

|구성 요소|역할|
|---|---|
|SSH Client|SSH 연결 및 인증 요청|
|SSH Agent|개인키 관리 및 전자서명 생성|
|SSH Server|전자서명 검증 및 사용자 인증|

- **SSH Agent는 Passphrase를 저장하는 프로그램이 아님, 개인키를 관리하고 서명 작업을 대신 수행하는 프로세스**

<br>

### 3.3 SSH Agent 사용 목적

SSH Agent 사용하지 않는 경우:

```bash
git fetch origin
get pull origin dev
git push origin dev
```

- 각 명령어가 새로운 SSH 연결을 생성하고 다른 재사용 수단이 없다면 매번 Passphrase를 입력하여 개인키 잠금을 해제하여 전자서명 생성해야 함

---

SSH Agent 사용하는 경우: 개인키를 등록할 때 Passphrase 입력하여 잠금을 해제하고, **이후 인증 요청에서는 메모리에 등록된 개인키 재사용**

<br>

### 3.4 SSH Agent의 개인키 관리 방식

![SSH Agent 개인키 관리 방식](./assets/09_SSH%20Agent의%20개인키%20관리%20방식.png)

|구분|디스크(SSD)|메모리(RAM)|
|---|---|---|
|저장 대상|암호화된 개인키 파일|Agent에 등록된 개인키|
|데이터 특성|비휘발성|휘발성|
|전원 종료 시|데이터 유지|데이터 소멸|
|개인키 사용|잠금 해제 필요|Agent를 서명 가능|

SSH Agent에 개인키를 등록한다고 해서 디스크에 저장된 기존 개인키 파일의 암호화가 해제되는 것이 아님

디스크에는 여전히 Passphrase로 보호된 개인키 파일이 존재하고, SSH Agent는 서명에 사용할 수 있는 키를 메모리에서 관리하는 구조

<br>

### 3.5 SSH Agent를 활용한 인증 과정

![SSH Agent 활용 인증 과정](./assets/10_SSH%20Agent%20활용%20인증%20과정.png)

SSH Agent가 SSH Client에게 개인키 자체를 반환하는 것이 아님

**SSH Client는 서명할 데이터를 전달**하고 **SSH Agent는 해당 개인키로 생성한 전자서명을 반환**

|작업|수행 주체|
|---|---|
|Git 명령어 실행|Git|
|SSH 연결 생성|SSH Client|
|개인키 관리|SSH Agent|
|전자서명 생성|SSH Agent|
|전자서명 전송|SSH Client|
|전자서명 검증|GitHub|

<br>

### 3.6 `ssh-agent` 와 `ssh-add`

SSH Agent를 관리할 때 사용되는 두 가지 대표적인 명령어

#### 3.6.1 `ssh-agent`

```bash
ssh-agent -s

# 실행 결과 예시
SSH_AUTH_SOCK=/var/folders/.../agent.12345;
export SSH_AUTH_SOCK;
SSH_AGENT_PID=12345;
export SSH_AGENT_PID;
echo Agent pid 12345;
```

**SSH Agent를 실행**하고, 해당 **Agent에 접근하기 위해 사용할 환경변수 설정 명령어 출력**

출력된 명령어가 현재 Shell에 자동으로 실행되는 것 아님

그래서 일반적으로 다음과 같은 형태 사용

```bash
eval "$(ssh-agent -s)"
```

|구성|역할|
|---|---|
|`ssh-agent -s`|Agent 실행 및 Shell 명령어 출력|
|`$(...)`|명령어 실행 결과를 문자열로 치환|
|`eval`|전달받은 문자열을 Shell 명령어로 실행|
|`SSH_AUTH_SOCK`|Agent와 통신할 소켓의 경로|
|`SSH_AGENT_PID`|Agent 프로세스 식별 번호|

---

#### 3.6.2 `ssh-add`

실행 중인 **SSH Agent에 개인키를 등록하거나 등록된 개인키를 관리**하는 프로그램

```bash
ssh-add ~/.ssh/id_ed25519
```

|명령어|설명|
|---|---|
|`ssh-add ~/.ssh/id_ed25519`|개인키 등록|
|`ssh-add -l`|등록된 키의 Fingerprint 조회|
|`ssh-add -L`|등록된 키의 공개키 조회|
|`ssh-add -d ~/.ssh/id_ed25519`|특정 키 등록 해제|
|`ssh-add -D`|모든 키 등록 해제|
|`ssh-add -t 3600 ~/.ssh/id_ed25519`|개인키를 1시간 동안 등록|

<br>

### 3.7 SSH Agent 상태 구분

**SSH Agent가 실행 중이라는 것과 개인키가 등록되어 있다는 것은 서로 다른 상태**

#### 상태 1. Agent 연결 성공 및 키 등록 완료

`256 SHA256:ABCd...(ED25519)`

종료 코드: 0

Agent에 연결할 수 있으며 등록된 키가 존재하는 상태

---

#### 상태 2. Agent 연결 성공 및 등록된 키 없음

`The agent has no identites.`

종료 코드: 1

Agent는 접근 가능하지만 등록된 개인키가 없는 상태

---

#### 상태 3. Agent 연결 실패

`Could not open a connection to your authentication agent.`

종료 코드: 2

Agent와 통신할 수 없는 상태. Agent 미실행이나 잘못된 소켓 경로 등이 원인

---

```bash
# 종료 코드 확인 명령어:
echo $?
```

<br>

### 3.8 SSH Agent의 생명주기 (Lifecycle)

SSH Agent도 운영체제에서 실행되는 하나의 프로세스

![SSH Agent 생명 주기](./assets/11_SSH%20Agent%20생명주기.png)

SSH Agent 프로세스가 종료되는 경우 메모리에 등록되어 있던 개인키도 사라짐

다만 Terminal을 종료한다고 해서 반드시 SSH Agent도 종료되는 것이 아님. Agent의 실행 방식과 운영체제의 프로세스 관리 방식에 따라 계속 실행될 수 있음

<br>

### 3.9 SSH Agent의 보안 특성

SSH Agent는 개인키 파일의 암호화를 유지하면서 편의성은 높여주지만, 보안 위험을 완전히 제거하지는 않음

**Agent 소켓에 접근할 수 있는 다른 프로세스가 있다면 개인키 자체를 가져오지 않더라도 전자서명 생성을 요청 가능**

따라서 **Agent의 소켓 접근 권한을 보호**하고, 필요에 따라 **개인키 등록 시간을 제한**하거나 **사용하지 않는 키를 등록 해제**하는 것이 중요

<br>

### 3.10 머찌계 트러블슈팅과의 연관성

![머찌계 프로젝트 개발 환경](./assets/12_머찌계%20프로젝트%20개발%20환경.png)

MacBook에서 VS Code를 사용하고 있지만, `git fetch origin` 명령어가 실제로 실행되는 환경은 Mac mini

따라서 Agent Forwarding을 사용하지 않는 기존 로컬 Agent 구성에서는 Mac mini의 SSH Agent를 중심으로 다음 사항을 확인해야 함

- SSH Agent 프로세스가 실행 중인가?
- Remote Shell에서 해당 Agent에 접근할 수 있는가?
- Agent에 개인키가 등록되어 있는가?
- 새로운 Remote Shell에서도 동일한 Agent를 사용할 수 있는가?

단순히 SSH Agent가 실행되는 것만으로 모든 문제 해결이 아닌 **SSH Client가 실행 중인 Agent에 접근**할 수 있는가, **인증에 필요한 개인키가 해당 Agent에 등록되어 있는가** 확인 필요



 