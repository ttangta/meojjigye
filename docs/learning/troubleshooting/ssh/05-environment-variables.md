# 제5단원. 환경변수 (Environment Variable)

### 5.1 학습 목표

- 환경변수의 정의와 사용 목적
- Shell Variable과 Environment Variable의 차이
- `export` 명령어의 동작 원리
- 부모·자식 프로세스 간 환경변수 상속
- `SSH_AUTH_SOCK` 과 `SSH_AGENT_PID` 역할
- `eval "$(ssh-agent -s)"` 의 동작 원리

<br>

### 5.2 환경변수

환경변수(Environment Variable)는 **프로세스의 실행 환경에 관한 정보를 전달하기 위해 사용하는 이름과 값의 쌍 (Key-Value Pair)**

프로그램은 환경변수를 참조하여 실행 환경에 따라 서로 다른 동작을 수행할 수 있음

#### 환경변수를 사용하는 이유

**프로그램 내부에 실행 환경에 관한 정보를 직접 작성**하면 **환경이 변경될 때마다 프로그램을 수정해야 함**

단, 환경변수 자체가 데이터를 암호화하거나 보안을 보장하는 것은 아님

![환경변수의 필요성](./assets/19_환경변수의%20필요성.png)

<br>

### 5.3 Shell Variable 과 Environment Variable

#### 5.3.1 Shell Variable (셀 변수)

현재 Shell에서 관리하는 변수

```bash
# Shell Varialbe 선언 및 할당
PROJECT_NAME="meojjigye"

# 변수 확인
echo "$PROJECT_NAME"
```

새로 선언한 변수가 자동으로 외부 프로그램에 전달되는 것은 아님

---

#### 5.3.2 Environment Variable (환경변수)

Shell 변수를 `export` 하면 이후 실행되는 외부 프로그램의 환경에 전달할 수 있다

```bash
export PROJECT_NAME="meojjigye"

PROJECT_NAME="meojjigye"
export PROJECT_NAME 
```

---

|구분|`Shell Variable`|`Environment Variable`|
|---|---|---|
|현재 Shell에서 참조|가능|가능|
|자식 프로세스에 전달|기본적으로 불가능|가능|
|선언 방법|`NAME=value`|`export NAME=value`|
|주요 목적|Shell 내부 상태 관리|프로그램 실행 환경 전달|

[Shell Variable](./assets/20_Shell%20Variable.png) | [Environment Varaible](./assets/21_Environment%20Variable.png)

<br>

### 5.4 환경변수의 조회 및 관리

#### 5.4.1 환경변수 조회

```bash
# 현재 프로세스 환경에서 전달된 환경변수를 조회하는 명령
printenv

# 특정 환경변수만 조회도 가능
printenv HONE
printenv PATH
printenv SSH_AUTH_SOCK
```

---

#### `echo` 와 `printenv` 의 차이

`echo` 를 실행하기 전에 Shell이 변수의 값을 확정 : 일반 Shell 변수도 출력

`printenv` 프로세스가 전달받은 환경에서 변수 조화 

---

#### 5.4.2 환경변수 삭제

```bash
unset PROJECT_NAME
```

`unset`은 현재 Shell에 존재하는 변수를 제거하는 명령어이다. 해당 변수에 `export` 가 적용되어 있다면, 이후 실행되는 자식 프로세스의 환경변수에도 해당 변수가 포함되지 않는다. 단, 이미 실행 중인 자식 프로세스의 환경변수에는 영향을 주지 않는다.

---

#### 5.4.3 정리

|명령어|역할|
|---|---|
|`NAME=value`|Shell 변수 선언 및 값 할당|
|`export NAME`|변수를 이후 프로그램의 환경에 포함|
|`echo "$NAME"`|Shell 변수 확장 결과 출력|
|`printenv NAME`|전달받은 환경변수 조회|
|`env`|환경변수 조회 또는 환경을 지정하여 명령 실행|
|`unset NAME`|현재 Shell의 변수 제거|
|`set`|Shell 변수 등을 조회할 수 있는 Shell 내장 명령어|

<br>

### 5.5 환경변수의 상속 (Inheritance)

일반적으로 **부모 프로세스에서 외부 프로그램을 실행**하면 **해당 프로그램은 부모가 전달한 환경을 가지고 실행**

![환경변수의 상속](./assets/22_환경변수의%20상속.png)

#### 운영체제 관점에서의 동작

|단계|환경변수 처리|
|---|---|
|`fork()`|자식 프로세스가 부모의 메모리 상태를 복제하여 시작|
|`exec()`계열|새로운 프로그램을 실행하면서 전달된 환경을 사용|
|프로그램 실행|전달받은 환경변수를 참조하여 동작|

#### 환경변수는 실시간으로 공유되지 않는다.

환경변수의 상속은 부모와 자식이 **하나의 환경변수 저장 공간을 공유한다는 의미가 아님**

- 부모의 환경은 새로운 자식 프로세스에 전달될 수 있다.
- 부모가 환경변수를 변경해도 이미 실행 중인 자식의 환경은 자동으로 변경되지 않는다.
- 자식이 자신의 환경변수를 변경해도 부모의 환경은 자동으로 변경되지 않는다.
- 독립적인 Shell 사이에서도 환경변수가 자동으로 동기화되지 않는다.

<br>

### 5.6 환경변수의 생명주기와 영속성

환경변수는 기본적으로 프로세스의 실행 환경에 존재

```bash
export PROJECT_NAME="meojjigye"
```

해당 값이 영구적으로 저장되는 것 아님

현재 Shell을 종료하면 해당 Shell이 관리하던 환경도 사라짐. 다만 이미 환경을 전달받아 독립적으로 실행 중인 다른 프로세스에서는 그 값이 남아 있을 수 있음

#### 환경변수를 지속적으로 설정하는 방법

Shell이 시작될 때 실행되는 설정 파일에 환경변수 설정 명령어 작성 가능

macOSdml `zsh` 에서 사용하는 대표적인 설정 파일

|설정 파일|주요 실행 시점|
|---|---|
|`~/.zshenv`|일반적인 zsh 시작 시|
|`~/.zprofile`|Login Shell 시작 시|
|`~/.zshrc`|Interactive Shell 시작 시|
|`~/.zlogin`|Login Shell 시작 과정 후반|
|`~/.zlogout`|Login Shell 종료 시|

#### `.zshrc` 동작 원리

```bash
export PROJECT_NAME="meojjigye"
```

![zshrc 동작 원리](./assets/23_zshrc%20동작원리.png)

환경변수 자체를 영구적으로 유지하는 것이 아니라 **환경변수를 설정하는 명령어를 파일에 저장하고 새로운 Shell에서 다시 실행함**

---

#### `source` 명령어

**이미 실행 중인 Shell에서 설정 파일을 다시 실행**

```bash
source ~/.zshrc
```

`source` 는 **지정한 파일의 명령어를 현재 Shell의 실행 환경에서 수행**

별도의 자식 Shell에서 실행하는 것과 달리 **현재 Shell의 변수와 환경을 변경**

<br>

### 5.7 SSH_AUTH_SOCK 과 SSH_AGENT_ID

#### 5.7,1 SSH_AUTH_SOCK

SSH Agent와 통신하기 위한 Unix Domain Socket 경로를 저장하는 환경변수

```bash
echo "$SSH_AUTH_SOCK"
```

SSH Client 와`ssh-add`는 일반적으로 해당 경로를 이용하여 SSH Agent에 연결

---

#### 5.7.2 SSH_AGENT_PID

SSH Agent 프로세스의 PID와 정보를 저장하는 환경변수

```bash
echo "$SSH_AGENT_PID"
```

---

#### 5.7.3 SSH_AUTH_SOCK 와 SSH_AGENT_PID

![SSH_AUTH_SOCK 와 SSH_AGENT_PID](./assets/24_SSH_AUTH_SOCK%20와%20SSH_AGENT_PID.png)

|구분|SSH_AUTH_SOCK|SSH_AGENT_PID|
|---|---|---|
|저장 정보|소켓 경로|프로세스 식별 번호|
|주요 목적|Agent 통신|Agent 프로세스 식별|
|데이터 형식|경로 문자열|PID를 나타내는 문자열|
|일반적인 Agent 통신에 필요|필요(별도 연결 설정이 없다면)|필요하지 않음|

<br>

### 5.8 `eval "$(ssh-agent -s)"` 동작 원리

```bash
eval "$(ssh-agent -s)"
```

#### 5.8.1 `ssh-agent -s`

SSH Agent를 실행하고 Bourne 계열 Shell에서 사용할 수 있는 설정 명령어를 표준 출력으로 반환

출력 예시:

```bash
SSH_AUTH_SOCK=/tmp/ssh-abc/agent.2047;
export SSH_AUTH_SOCK;
SSH_AGENT_PID=2048;
export SSH_AGENT_PID;
echo Agent pid 2048;
```

출력된 문자열은 Shell 명령어 형태의 텍스트

단순히 화면에 출력했다고 해서 현재 Shell에서 해당 명령어가 실행된 것 아님

---

#### 5.8.2 Command Substitution (명령어 치환)

```bash
$(명령어)
```

명령어를 실행하고 표준 출력 결과를 문자열로 치환 

---

#### 5.8.3 `eval`

전달받은 문자열을 Shell 명령어로 다시 해석하여 현재 Shell에서 실행

```bash
eval 'export MEOJJIGYE_TEST="hello"
```

실행 이후 현재 Shell에서 해당 환경변수 참조 가능

---

#### 5.8.4 전체적 흐름

SSH Agent가 자신의 실행 정보를 부모 Shell의 환경변수에 직접 설정하는 것이 아니라, 설정 명령어를 출력하고 부모 Shell이 `eval`을 통해 직접 실행하는 구조

**자식 프로세스가 부모 프로세스의 환경을 직접 변경할 수 없다는 원칙과 연결**

<br>

### 5.9 머찌계 트러블슈팅 코드에 적용

현재 `.zshr` 코드에 아래와 같이 작성:

```bash
if [[ -z "$SSH_AUTH_SOCK" ]]; then
  export SSH_AUTH_SOCK="$HOME/.ssh/ssh-agent.sock"
fi
```

새로운 Shell에서도 지정된 Agent 소켓 경로를 사용할 수 있도록 하는 것

다만, 환경변수를 설정했다고 해서 SSH Agent가 생성되는 것 아님. 또한 소켓 파일이 생성되거나 개인키가 등록되는 것도 아님. 

기존 값이 비어 있지 않더라도 실제로 유효한 소켓 경로인지 별도의 확인 필요