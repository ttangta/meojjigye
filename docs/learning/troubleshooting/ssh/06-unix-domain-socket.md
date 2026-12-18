# 제6단원, Unix Domain Socket

### 6.1 학습 목표

- IPC(Inter-Process Communication)의 개념
- Socket의 정의와 역할
- Network Socket과 Unix Domain Socket의 차이
- Unix Domain Socket의 생성 및 통신 원리
- Socket 파일의 특징과 생명 주기
- SSH Agent와 SSH Client 통신 구조

<br>

### 6.2 IPC(Inter-Process Communication)

IPC란 **프로세스 간 통신**을 의미. **독립적인 프로세스들이 데이터를 교환하거나 서로의 동작을 제어**하기 위해 사용하는 메커니즘

일반적으로 한 프로세스는 다른 프로세스의 메모리에 직접 접근할 수 없음. 운영체제가 프로세스의 메모리 공간을 보호하기 때문

이러한 제약을 해결하기 위해 운영체제는 다양한 IPC 메커니즘 제공

![프로세스와 IPC 개념도](./assets/25_IPC%20개념도.png)

<br>

### 6.3 Socket

프로세스가 데이터를 송수신하기 위해 사용하는 **통신 엔드포인트(Communication Endpoint)**

Endpoint란 통신이 이루어지는 한쪽 끝 지점 의미

Socket은 특정 프로세스 자체를 의미하는 것도 아니고, 데이터를 전달하는 통신 경로 전체를 의미하는 것도 아님

![Socket의 개념도](./assets/26_Socket.png)

각 프로세스는 자신의 Socket을 통해 데이터를 송수신. 운영체제가 실제 데이터 전달을 처리

#### Socket의 주요 구성 요소

|구성 요소|역할|
|---|---|
|Address|통신 대상의 주소|
|Address Family|주소 체계 및 통신 영역 지정|
|Socket Type|데이터 전달 방식 지정|
|Protocol|사용할 통신 프로토콜 지정|
|File Descriptor|프로세스가 Socket에 접근하기 위한 식별자|

Socket은 네트워크 통신에만 사용되는 기술이 아님. 동일한 컴퓨터 내부에서 프로세스끼리 통신하는 데에도 사용 가능

<br>

### 6.4 Network Socket과 Unix Domain Socket 

#### 6.4.1 Internet Domain Socket

IP 주소와 Port 번호를 이용하여 통신하는 Socket

동일한 컴퓨터 내부에서도 사용할 수 있고, 네트워크를 통해 다른 컴퓨터와 통신할 수도 있음

---

#### 6.4.2 Unix Domain Socket (UDS)

동일한 운영체제 내부에서 프로세스끼리 통신하기 위한 Socket

파일시스템 경로를 주소로 사용할 수 있음

----

#### 6.4.3 Internet Domain Socket 과 Unix Domain Socket 차이

![Internet Domain Socket 과 Unix Domain Socket](./assets/27_Internet%20Domain%20Socket%20&%20Unix%20Domain%20Socket.png)

|구분|Internet Domain Socket|Unix Domain Socket|
|---|---|---|
|Address Family|`AF_INET`, `AF_INET6`|`AF_UNIX`|
|주소|IP 주소 + Port|주로 파일시스템 경로|
|원격 통신|가능|직접 토신 불가능|
|로컬 통신|가능|가능|
|TCP/IP Stack|사용|사용하지 않음|
|대표 사례|HTTP, 원격 DB 접속|SSH Agent, 로컬 DB 접속|

<br>

### 6.5 File Descriptor (파일 디스크립터)

File Descriptor(FD)는 **프로세스가 운영체제에서 관리하는 열린 파일이나 Socket 등의 자원에 접근하기 위해 사용**하는 **정수형 식별자**

Unix 계열 운영체제에서 일반적으로 다음 세 가지 FD가 기본적으로 제공:

|FD|이름|역할|
|---|---|---|
|0|Standard Input (stdin)|표준 입력|
|1|Standard Output (stdout)|표준 출력|
|2|Standard Error (stderr)|표준 에러|

#### Socket과 File Descriptor의 관계

프로세스가 `socket()` 시스템 호출을 사용하여 Socket을 생성하면 운영체제는 해당 Socket에 접근할 수 있는 FD 반환

<br>

### 6.6 Unix Domain Socket 생성 및 통신 원리

#### 6,6,1 주요 시스템 호출

|시스템 호출|역할|
|---|---|
|`socket()`|Socket 생성|
|`bind()`|Socket에 주소 할당|
|`listen()`|연결 요청을 받을 수 있는 상태로 전환|
|`connect()`|상태 Socket에 연결 요청|
|`accept()`|연결 요청을 수락하고 연결용 Socket 획득|
|`read()`/ `recv()`|데이터 수신|
|`write()`/ `send()`|데이터 송신|
|`close()`|FD 닫기|

<br>

### 6.7 Socket 파일

Unix Domain Socket은 파일시스템 경로를 주소로 사용할 수 있음

하지만 해당 파일은 일반적인 텍스트 파일이나 데이터 파일과 다름

Socket 파일은 프로세스가 해당 통신 엔드포인트를 찾을 수 있도록 파일시스템이 나타내는 특수 파일

#### 일반 파일과 Socket 파일 차이

|구분|일반 파일|Socket 파일|
|---|---|---|
|주요 목적|데이터 저장|프로세스 간 통신 주소 제공|
|내용|텍스트, 바이너리 데이터 등|일반 파일처럼 저장된 데이터 아님|
|접근 방식|`open()`, `read()` 등|`socket()`, `connect()` 등|
|파일 유형 표시|`-`|`s`|
|프로세스와 관계|프로세스 없어도 데이터 유지|통신하려면 실제 Socket 연결 대상 필요|

<br>

### 6.8 Socket 파일의 생명주기

파일시스템 경로를 사용하는 Unix Domain Socket의 일반적인 생명주기

#### 1. Socket 생성
- 프로새스가 `socket()` 을 호출

#### 2. 주소 할당
- `bind()`를 통해 파일시스템에 Socket 경로를 생성

#### 3. 연결 대기 및 통신
- 다른 프로세스가 해당 경로를 이용하여 연결

#### 4. Socket 종료
- 관련 FD가 모두 닫히면 해당 Socket 자원이 해제

#### 5. Socket 경로 정리
'- 프로그램이 파일시스템에 남은 Socket 경로를 제거

<br>

### 6.9 SSH Agent와 Unix Domain Socket

![SSH Agent와 Unix Domain Socket](./assets/28_SSH%20Agent와%20Unix%20Domain%20Socket.png)

1. Shell에서 `git fetch origin` 실행
2. Git이 SSH Client 실행
3. SSh Client가 상속받은 `SSH_AUTH_SOCK` 확인
4. 해당 경로를 이용하여 SSH Agent와 연결
5. SSH Agent에 등록된 키 정보를 조회하고 필요한 서명을 요청
6. SSH Agent가 메모리에 등록된 개인키를 이용하여 서명을 생성
7. 생성된 서명을 Unix Domain Socket을 통해 SSH Client에 반환
8. SSH Client가 GitHub에 서명을 전달하여 인증을 진행

SSH Agent가 GitHub에 직접 접속하는 것이 아님

SSH Agent는 로컬 프로세스의 서명 요청을 처리하고, 실제 GitHub와의 네트워크 통신은 SSH Client가 담당

또한 일반적인 SSH Agent 인증 과정에서는 개인키 자체를 SSH Client에 반환하지 않음

