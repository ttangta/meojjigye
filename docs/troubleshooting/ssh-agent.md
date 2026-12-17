# VSCode Remote SSH 환경에서 GitHub 인증 문제 해결

- 작성 일지: 2026-12-16 ~ 17
- 프로젝트: 머찌계 (Meojjigye)
- 작업 브랜치: `docs/postgresql-setup`

## 1.  문제 발생

MacBook에서 VSCode Remote SSH을 통해 Mac mini에 접속하여 머찌게 프로젝트의 Git 작업을 진행하던 중,

다음 명령어를 실행할 때마다 SSH 개인키의 Passphrase를 입력해야하는 문제 발생.

```bash
git fetch origin
```

발생 메시지:

```text
Enter passphrase for key '~/.ssh/id_*******`;
```

기존 SSH Key가 이미 생성되어 있으며 GitHub에도 공개키가 등록되어 있는 상태였으므로, SSH 인증 환경을 점검해봄

<br>

## 2. 원인 분석

### 2.1 기존 SSH Key 확인

```bash
ls -al ~/.ssh
```

기존 개인키와 공개키가 정상적으로 존재함 확인

- `id_ed25519` : SSH 개인키
- `id_ed25519.pub` : SSH 공개키

따라서 SSH Key를 재발급할 필요는 없다고 판단.

### 2.2 SSH Agent 연결 상태 확인

```bash
ssh-add -l
```

실행 결과:

```text
Could not open a connection to your authentication agent.
```

현재 셀에서 SSH Agent와 통신할 수 없는 상태 확인

### 2.3 SSH Agent 실행 및 개인키 등록

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

기존 개인키의 Passphrase를 입력하여 SSH Agent에 개인키를 등록

```bash
ssh -T git@github.com
```

GitHub SSH 인증에 성공

그러나 별도의 VSCode 터미널에서는 여전히 Passphrase 입력을 요구

### 2.4 환경변수 확인

```bash
echo $SSH_AUTH_SOCK
```

일반 원격 터미널에서는 소켓 경로가 출력되었으나, VSCode 터미널에서는 아무런 값도 출력되지 않음

이는 SSH Agent와 통신하기 위한 환경변수가 서로 다른 셸 세션(Shell Session)에 자동으로 공유되지 않았기 때문

<br>

## 3. 문제의 원인

SSH Key 자체의 문제가 아니라, VSCode 터미널에서 SSH Agent와 통신하기 위한 `SSH_AUTH_SOCK` 환경변수가 설정되지 않은 것이 직접적 원인

SSH Agent는 독립적인 프로세스로 실행되며, SSH 클라이언트는 Unix Domain Socket을 통해 Agent에 인증 서명을 요청

따라서 Agent가 실행 중이더라도 소켓 연결 정보가 현재 셀에 설정되어 있지 않으면 사용할 수 없다.

<br>

## 4. 임시 해결 방법

기존 SSH Agent가 실행 중인 터미널에서 소켓 경로 확인

```bash
echo $SSH_AUTH_SOCK
```

확인한 소켓 경로를 VSCode 터미널의 환경변수로 설정

```bash
export SSH_AUTH_SOCK="<기존 Agent의 소켓 경로>"
```

이후 다음 명령어를 통해 연결 상태 검증

```bash
ssh-add -l
ssh -T git@github.com
```

기존 개인키를 재사용하여 GitHub 인증에 성공

다만 해당 방식은 현재 셸 세션(Shell Session)에만 적용되며, Agent를 다시 실행할 경우 소켓 경로가 달라질 수 있음.

<br>

## 5. SSH Agent 자동 연결 환경 구축

### 5.1 기존 SSH 설정 확인

```bash
cat ~/.ssh/config
```

기존 설정은 다음과 같음

```ssh-config
Host github.com
  HostName github.com
  User git
  AddKeysToAgent yes
  UseKeychain yes
  IdentityFile ~/.ssh/id_ed25519
```

|설정|역할|
|---|---|
|Host|설정을 적용할 접속 대상|
|HostName|실제 접속 대상 서버|
|User|SSH 인증 사용자|
|AddKeysToAgent|인증에 사용할 개인키를 Agent에 등록|
|UseKeychain|macOS Keychain을 통한 Passphrase 관리|
|IdentityFile|사용할 개인키 경로|

### 5.2

```bash
cp -p ~/.zshrc ~/.zshrc.backup
```

기존 개발 환경의 설정을 보호하고, 문제 발생 시 복구할 수 있도록 백업

### 5.3

```bash
/usr/bin/ssh-add --apple-use-keychain ~/.ssh/id_ed25519
```

개인키를 SSH Agent에 등록하고 Passphrase를 macOS Keychain에 저장하도록 설정

### 5.4 고정 소켓 경로 설정

```bash
nano ~/.zshrc
```

기존 설정 파일 하단에 다음 코드 추가

```bash
# SSH Agent configuration
if [[ -z "$SSH_AUTH_SOCK" ]]; then
  export SSH_AUTH_SOCK="$HOME/.ssh/ssh-agent.sock"

  /usr/bin/ssh-add -l > /dev/null 2>&1
  if [[ $? -eq 2 ]]; then
    if [[ ! -e "$SSH_AUTH_SOCK" ]]; then
      /usr/bin/ssh-agent -a "$SSH_AUTH_SOCK" -s >/dev/null
    fi
  fi
fi
```

고정 소켓 경로를 사용하여 여러 터미널에서 동일한 SSH Agent를 재사용할 수 있도록 구성

기존 환경변수가 설정되어 있지 않는 경우에만 고정 소켓 경로를 설정하며, Agent 연결에 실패하고 해당 경로가 존재하지 않는 경우 새로운 SSH Agent를 실행

### 5.5 Zsh 문법 검사

```bash
zsh -n ~/.zshrc
```

문법 오류가 발생하지 않음을 확인

### 6. 해결 결과 검증

### 6.1 새로운 터미널의 환경변수 확인

```bash
echo $SSH_AUTH_SOCK
```

설정한 고정 소켓 경로가 정상적으로 출력

### 6.2 SSH Agent 연결 확인

```bash
ssh-add -l
```

최초 실행 결과:

```text
The agent has no identities
```

SSH Agent와 정상적으로 통신할 수 있으나, 아직 개인키가 등록되지 않은 상태임을 확인

### 6.3 GitHub 인증 및 개인키 자동 등록

```bash
ssh -T git@github.com
```

최초 인증에서는 Passphrase 입력이 필요했음

인증 이후 SSH Agent 개인키가 자동으로 등록되었음을 확인

```bash
ssh-add -l
```

이후 GitHub에 다시 접속하였을 때는 Passphrase 입력 없이 인증에 성공

### 6.4 여러 터미널 간 Agent 공유 검증

새로운 VSCode 터미널을 생성한 후 아래의 명령어 실행

```bash
echo $SSH_AUTH_SOCK
ssh-add -l
ssh -T git@github.com
```

검증 결과:

- 동일한 고정 소켓 경로 사용
- 기존 SSH 개인키 재사용
- Passphrase 입력 없이 GitHub 인증 성공

### 6.5 실제 Git 작업 검증

```bash 
git fetch origin
git branch -vv
```

Passphrase를 반복 입력하지 않고 원격 저장소의 정보를 정상적으로 가져옴

<br>

## 7. 해결 전후 비교

|항목|해결 전|해결 후|
|---|---|---|
|SSH Agent 연결|실패|성공|
|소켓 경로|세션별 설정|고정 경로 사용|
|개인키 관리|직접 잠금 해제|Agent를 통한 재사용|
|터미널 간 인증 공유|불가능한 상태|가능|
|Passphrase 입력|반복 입력|Agent에 키 등록 후 생략|
|GitHub 인증|가능|가능|

<br>

## 8. 남은 개선 사항

- [ ] Keychain을 통한 최초 Passphrase 자동 조회 검증
- [ ] VSCode Remote SSH 재접속 이후 동작 검증
- [ ] Mac mini 재부팅 이후 동작 검증
- [ ] 비정상 종료 후 남은 소켓 파일이 자동 복구
- [ ] 유효하지 않은 SSH_AUTH_SOCK 환경변수 처리
- [ ] 동시 터미널 실행 시 Agent 중복 실행 방지 강화

현재 구성은 정상적으로 실행 중인 SSH Agent를 여러 터미널에서 재사용하는 목적을 충족.

다만 모든 예외 상황에 대한 자동 복구를 보장하는 구성은 아니므로 추후 개선 예정

<br> 

## 9. 배운점

- SSH 공개키 기반 인증
- 개인키와 공개키의 역할
- Passphrase와 SSH Agent
- 프로세스와 PID
- 셸 세션(Shell Session)과 환경변수
- Unix Domain Socket
- IPC(Inter-Process Communication)
- Zsh 초기화 설정 파일
- macOS Keychain
- 문제 원인 분석 및 단계별 검증