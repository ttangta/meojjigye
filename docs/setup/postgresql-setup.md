# PostgreSQL 개발 환경 구축

- 작업 일자: 2026-12-16
- 프로젝트: 머찌계 (Meojjigye)
- 작업 브랜치: `docs/postgresql-setup`

## 1. 구축 목적

머찌계 프로젝트에서 회원 정보, 소비 기록, 소비 목표, 

개선 계획 및 월간 리포트를 체계적으로 관리하기 위해

관계형 데이터베이스 환경을 구축한다.

<br>

실제 서비스 운영을 고려하여 개발 초기부터 PostgreSQL을 사용하고, Django와 연동할 수 있는 기반을 마련한다.

<br>

## 2. PostgreSQL 선택 이유

- 관계형 데이터를 체계적으로 관리할 수 있다.
- 트랜잭션을 통해 데이터의 일관성을 유지할 수 있다.
- 동시 접속 및 데이터 처리에 적합하다.
- Django에서 공식적으로 지원하는 DBMS이다.
- 개발 환경과 운영 환경의 데이터베이스 차이를 줄일 수 있다.

<br>

## 3. 개발 환경

|항목|구성|
|---|---|
|개발 장비|Mac mini|
|운영체제|macOS|
|아키텍처|Apple Silicon (ARM64)|
|패키지 관리자|Homebrew|
|DBMS|PostgreSQL 18.7|
|개발 도구|VSCode Remote SSH|
|백엔드 프레임워크|Django (연동 예정)|

<br>

## 4. PostgreSQL 설치

### 4.1 설치 환경 확인

```bash
brew --version
uname -m
```

### 4.2 PostgreSQL 설치

```bash
brew install postgresql@18
```

Homebrew를 통해 PostgreSQL 및 필요한 의존성을 설치한다.

PostgreSQL은 프로젝트 디렉터리와 분리하여 관리하며, 설치 과정에서 기본 Database Cluster가 초기화된다.

### 4.3 설치 경로

|구분|경로|
|---|---|
|프로그램|`/opt/homebrew/Cellar/postgresql@18/18.7`|
|실행 파일 접근 경로|`/opt/homebrew/opt/postgresql@18/bin`|
|데이터 저장 경로|`/opt/homebrew/var/postgresql@18`|

### 4.4 설치 버전 확인

```bash
/opt/homebrew/opt/postgresql@18/bin/psql --version
```

<br>

## 5. PostgreSQL 서버 실행

```bash
brew services start postgresql@18
```

Homebrew Services를 활용하여 PostgreSQL을 백그라운드 서비스로 실행한다.

사용자 로그인 시 서비스를 자동으로 시작하도록 등록하며, 터미널을 종료하더라도 서버 프로세스는 유지된다.

### 5.1 서비스 상태 확인

```bash
brew services list
```

### 5.2 관리자 접속

```bash
/opt/homebrew/opt/postgresql@18/bin/psql -d postgres
```

`psql`은 PostgreSQL 서버에 접속하여 SQL 및 관리 명령어를 실행할 수 있는 CLI 클라이언트이다.

<br>

## 6. Database 및 Role 생성

### 6.1 애플리케이션 전용 Role 생성

```sql
CREATE ROLE meojjigye_app WITH LOGIN;
```

### 6.2 Role 비밀번호 설정

```sql
\password meojjigye_app
```

### 6.3 프로젝트 전용 Database 생성

```sql
CREATE DATABASE meojjigye OWNER meojjigye_app;
```

PostgreSQL 관리자와 애플리케이션 계정을 분리하여 서버 전체에 대한 관리자 권한 노출을 최소화한다.

<br>

## 7. 인증 및 보안 설정

### 7.1 기존 인증 설정의 문제점

PostgreSQL 초기 설치 환경에서는 로컬 접속에 대해 `trust` 인증 방식이 설정되어 있었다.

`trust` 방식은 비밀번호 검증 없이 접속을 허용하므로 애플리케이션 계정의 비밀번호를 설정하더라도 실제 인증 과정에서 사용되지 않을 수 있다.

### 7.2 인증 설정 파일 확인

```sql
SHOW hba_file;
SHOW password_encryption;
SHOW listen_addresses;
```

### 7.3 관리자 비밀번호 설정

관리자 계정에도 비밀번호를 설정하여 인증 방식 변경 이후 정상적으로 접속할 수 있도록 한다.

### 7.4 인증 방식 변경

```bash
nano /opt/homebrew/var/postgresql@18/pg_hba.conf
```

기존 `trust` 인증 방식을 `scram-sha-256` 으로 변경한다.

```conf
local   all                                   scram-sha-256
host    all           all   127.0.0.1/32      scram-sha-256
host    all           all   ::1/128           scram-sha-256
local   replication   all                     scram-sha-256
host    replication   all   127.0.0.1/32      scram-sha-256
host    replication   all   ::1/128           scram-sha-256
```

### 7.5 설정 적용

```bash
brew services restart postgresql@18
```

### 7.6 네트워크 접근 제한

`listen_addresses` 설정은 `localhost`로 유지한다.

PostgreSQL의 외부 네트워크 직접 접속을 제한하고, Mac mini 내부에서 실행될 Django 애플리케이션이 로컬 TCP 연결을 통해 데이터베이스에 접근하도록 구성

<br>

## 8. 접속 및 권한 검증

### 8.1 애플리케이션 계정 접속

```bash
/opt/homebrew/opt/postgresql@18/bin/psql \
  -h 127.0.0.1  \
  -p 5432 \
  -U meojjigye_app  \
  -d meojjigye  \
  -W
```

### 8.2 현재 사용자 및 Database 확인

```sql
SELECT current_user, current_database();
```

실행 결과:

|current_user|current_database|
|---|---|
|meojjigye_app|meojjigye|

### 8.3 관리자 권한 확인

```sql
SELECT rolsuper, rolcreatedb, rolcreaterole
FROM pg_roles
WHERE rolname = current_user;
```

실행 결과:

|rolsuper|rolcreatedb|rolcreaterole|
|---|---|---|
|false|false|false|

애플리케이션 Role에 서버 전체를 관리하는 권한이 부여되지 않았음을 확인

이를 통해 관리자 계정과 애플리케이션 계정을 분리하고 최소 권한 원칙을 적용하기 위한 기반 마련

<br>

## 9. 최종 데이터베이스 구성

|항목|설정값|
|---|---|
|DBMS|PostgreSQL 18.7|
|Host|127.0.0.1|
|Port|5432|
|Database|meojjigye|
|Role|meojjigye_app|
|인증 방식|SCRAM-SHA-256|
|외부 직접 접속|제한|

비밀번호는 보안을 위해 문서 및 Git 저장소에 기록하지 않음

<br>

## 10. 구축 결과

- [x] PostgreSQL 설치
- [x] Database Cluster 초기화
- [x] PostgreSQL 서버 실행
- [x] 애플리케이션 전용 Role 생성
- [x] 프로젝트 전용 Database 생성
- [x] SCRAM-SHA-256 인증 설정
- [x] localhost TCP 접속 검증
- [x] 애플리케이션 Role 관리자 권한 검증
- [ ] 잘못된 비밀번호에 대한 접속 거부 검증
- [ ] Django와 PostgreSQL 연동
- [ ] Migration 및 테이블 생성 검증

<br>

## 11. 향후 작업

1. ERD 이론 학습
2. 머찌계 데이터베이스 논리 설계
3. 테이블 관계 및 제약조건 정의
4. 데이터베이스 상세 명세 작성
5. Django 프로젝트 초기화
6. Django PostgreSQL 연동
7. Django Model 구현 및 Migration
