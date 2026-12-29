# \[장애 보고서\] MariaDB 바이너리 로그 폭주로 인한 DB 중단 및 웹 콘솔 HTTP 500 장애

## 1. 장애 개요

* **발생 일시:** 2026-12-25 08:10:12 KST (복구 완료: 2026-12-29)

* **대상 시스템:** eyeCloudXOAR (단독 환경, MariaDB 11.4.12 / Port `13306`)

* **장애 증상:**

  * 웹 콘솔 접속 시 **HTTP 500 에러** 발생

  * DB 로컬 접속 불가: `ERROR 2002 (HY000): Can't connect to local server through socket '/var/lib/mysql/mysql.sock' (111)`

  * `mariadb.service` 상태 `failed (Result: exit-code)`

## 2. 원인 분석 (RCA)

### ① 직접 원인: `/` 파티션 디스크 92% 고갈

* MariaDB 바이너리 로그(`mysql-bins.000004` \~ `000023`)가 약 2주간 **약 21GB** 누적되면서 루트(`/`) 파티션 용량 초과 발생

* 공간 부족으로 임시 파일(`/tmp/wsrep_recovery.*`, `/var/lib/mysql/localhost.lower-test`) 생성에 실패(`No space left on device`, Err 28)하며 MariaDB 비정상 종료

### ② 근본 원인: SOAR 티켓 자동 생성 폭주 + 바이너리 로그 설정

* **SOAR 자동화 쓰기 폭주:** 탐지 이벤트마다 티켓이 자동 생성되도록 설정되어 있어, DB 내 `INSERT`/`UPDATE` 트랜잭션이 대량 발생

  * 상위 점유 테이블 확인 (`CloudESM` DB):

    * `SR_OVERLAP_TICKET` (중복 티켓): **1,683.38 MB / 약 574만 건**

    * `MGR_SEARCH_EVENT` (탐지 이벤트): **1,628.94 MB / 약 633만 건**

    * `SR_TICKET_EDGE_INFO` (티켓-플레이북 연결): **1,155.70 MB / 약 437만 건**

    * `SR_TICKET_FIELD_INFO` (티켓 필드 상세): **785.41 MB / 약 426만 건**

    * `MGR_EVENT_SAMPLING_LOG`: **728.00 MB / 약 629만 건**

* **바이너리 로그 누적:** 단독 환경임에도 `/etc/my.cnf`에 `log-bin = mysql-bins`가 활성화되어 있어, 위 변경 이력이 모두 바이너리 로그로 기록됨 (`expire_logs_days = 7`이 설정되어 있었으나 일일 생성량이 커서 로테이션 전 용량 한계 도달)

### ③ 2차 장애 원인: 수동 삭제 후 복구 충돌

* 공간 확보를 위해 바이너리 로그 파일을 수동 삭제한 뒤, 두 가지 충돌로 MariaDB 재기동이 거부됨

  1. 목록 파일(`mysql-bins.index`)과 실제 파일 목록 불일치

  2. 비정상 종료 시점의 **미결 트랜잭션 3건** 복구 기준(바이너리 로그) 소실 (`Found 3 prepared transactions!`)

## 3. 조치 및 해결 과정

### 1단계: 바이너리 로그 정리 및 인덱스/잠금 파일 초기화

디스크 여유 공간 확보 및 DB 기동 충돌 방지 처리

```
# 1. 누적된 바이너리 로그 파일 삭제 (실제 DB 데이터 보존)
rm -f /var/lib/mysql/mysql-bins.0*

# 2. 바이너리 로그 인덱스 파일 내용 초기화
cat /dev/null > /var/lib/mysql/mysql-bins.index

# 3. index 파일 소유권 복구
chown mysql:mysql /var/lib/mysql/mysql-bins.index

# 4. 비정상 종료 잔류 lock 파일 제거
rm -f /var/lock/subsys/mysql

```

* **확인:** `ls -la /var/lib/mysql/mysql-bins*` 실행 시 `mysql-bins.index`(크기 `0`, 소유자 `mysql mysql`)만 존재하고, `df -h /` 여유 공간 확보 확인

### 2단계: 실제 기동 실패(`[ERROR]`) 원인 확인

`journalctl`에 단순 `[Warning]`만 출력되므로 포그라운드 실행으로 에러 메시지 직접 확인

```
sudo -u mysql /usr/sbin/mariadbd --log-error=/dev/stderr 2>&1 | grep -iE "ERROR|Fatal|Abort|Can't"

```

* **확인된 에러:**
  `[ERROR] Found 3 prepared transactions! ... You have to start server with --tc-heuristic-recover switch to commit or rollback pending transactions.`

### 3단계: 미결 트랜잭션 롤백 복구 및 MariaDB 정상 기동

데이터 정합성을 위해 미결 트랜잭션 3건을 `ROLLBACK` 처리하며 1회 복구 기동 후, 일반 서비스로 전환

```
# 1. 복구 옵션으로 1회 기동 (대기 상태 진입 시 Ctrl + C로 종료)
sudo -u mysql /usr/sbin/mariadbd --tc-heuristic-recover=ROLLBACK

# 2. MariaDB 서비스 정상 시작 및 상태 확인
systemctl start mariadb
systemctl status mariadb

```

* **확인:** `Active: active (running)` 출력 및 `/var/lib/mysql/mysql.sock` 소켓 파일 생성 확인

### 4단계: 웹 콘솔(HTTP 500) 복구 확인

* 브라우저 `Ctrl + F5` 새로고침으로 HTTP 500 해소 및 로그인 화면 정상 접속 확인

* *(참고: DB 기동 후에도 커넥션 풀 꼬임으로 500이 지속될 경우 `/CloudESM/app`에서 `./stop.sh` → `./start.sh`로 전체 서비스 재기동)*

## 4. 재발 방지 대책

| 구분 | 조치 내용 | 적용 위치 / 명령어 | 
| ----- | ----- | ----- | 
| **DB 설정 변경** | **단독 환경(권장):** 복제(Replication) 미사용 시 바이너리 로그 비활성화 | `/etc/my.cnf` 내 `#log-bin = mysql-bins`, `#expire_logs_days = 7` 주석 처리 후 `systemctl restart mariadb` | 
| **DB 설정 대안** | **로그 유지 필요 시:** 보관 주기 단축 (2일) | `/etc/my.cnf` 내 `expire_logs_days = 2` 및 `binlog_expire_logs_seconds = 172800` 설정 후 재시작 | 
| **SOAR 룰 최적화** | 불필요한 테스트용 티켓 자동 생성 룰 및 중복 티켓 유발 플레이북 비활성화 / 임계치 조정 | 웹 콘솔 (이벤트 탐지 룰 / 플레이북 관리) | 
| **정기 모니터링** | `/` 파티션 사용률 및 `CloudESM` 상위 테이블 용량 주기적 점검 | `df -h /`, 아래 부록의 `information_schema.tables` 조회 쿼리 활용 | 

## 5. \[부록\] DB 테이블 용량 및 행 수 점유 확인 SQL 가이드

### 실행 명령어

리눅스 터미널에서 바로 실행하여 `CloudESM` DB 내 상위 15개 대용량 테이블을 조회합니다.

```
mysql -u root -p 
SELECT table_name,
       ROUND((data_length + index_length) / 1024 / 1024, 2) AS size_mb,
       table_rows
FROM information_schema.tables
WHERE table_schema = 'CloudESM'
ORDER BY (data_length + index_length) DESC
LIMIT 15;

```

### 명령어 및 SQL 문법 상세 설명

1. **터미널 접속 옵션 (`mysql -u root -p -P 13306 -e "..."`)**

   * `-u root`: `root` 계정으로 접속합니다.

   * `-p`: 비밀번호를 입력받도록 프롬프트를 띄웁니다.

   * `-P 13306`: MariaDB 기본 포트(3306)가 아닌, `/etc/my.cnf`에 설정된 `13306` 포트로 접속합니다.

   * `-e "..."`: DB 프롬프트에 들어가지 않고 따옴표 안의 SQL 쿼리를 실행한 뒤 결과를 출력하고 바로 종료합니다.

2. **`SELECT` 절 (조회할 컬럼 지정)**

   * `table_name`: 테이블 이름

   * `ROUND((data_length + index_length) / 1024 / 1024, 2) AS size_mb`:

     * `data_length`: 실제 데이터가 차지하는 바이트(Byte) 크기

     * `index_length`: 인덱스(색인)가 차지하는 바이트(Byte) 크기

     * `/ 1024 / 1024`: Byte → KB → MB(메가바이트) 단위로 변환

     * `ROUND(..., 2)`: 소수점 둘째 자리까지 반올림

     * `AS size_mb`: 출력되는 컬럼 제목을 `size_mb`로 지정

   * `table_rows`: 테이블에 들어있는 대략적인 행(데이터 건수) 수 *(참고: InnoDB 엔진 특성상 실시간 정확한 `COUNT(*)`가 아닌 통계 기반 추정치)*

3. **`FROM information_schema.tables`**

   * MariaDB 내부에 저장된 모든 데이터베이스와 테이블의 메타데이터(구조, 용량, 행 수 등)가 모여 있는 시스템 가상 테이블을 조회합니다.

4. **`WHERE table_schema = 'CloudESM'`**

   * 여러 데이터베이스 중 `CloudESM` 데이터베이스에 속한 테이블만 필터링합니다.

5. **`ORDER BY (data_length + index_length) DESC`**

   * `(데이터 용량 + 인덱스 용량)` 합계를 기준으로 **내림차순(`DESC`)** 정렬하여, 가장 용량을 많이 차지하는 테이블이 맨 위에 오도록 합니다.

6. **`LIMIT 15`**

   * 정렬된 결과 중 **상위 15개**만 잘라서 보여줍니다.