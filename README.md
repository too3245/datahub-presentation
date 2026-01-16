# DataHub Starter Project

Neo4j 커넥터를 제외한 DataHub 스타터 프로젝트입니다. 완전한 DataHub 핵심 스택(MySQL, Elasticsearch, Kafka, GMS, Frontend)을 포함합니다.

## 핵심 특징

✅ **완전한 DataHub 스택** - 모든 핵심 서비스 포함
✅ **Neo4j 제외** - 불필요한 Neo4j 커넥터 제외
✅ **Airflow 제외** - 간결한 구성
✅ **프로덕션 준비 가능** - 명확한 강화 경로
✅ **잘 문서화됨** - 상세한 가이드 및 문제 해결

## 목차

- [시스템 요구사항](#시스템-요구사항)
- [아키텍처](#아키텍처)
- [빠른 시작](#빠른-시작)
- [서비스 접근](#서비스-접근)
- [검증](#검증)
- [문제 해결](#문제-해결)
- [Neo4j 제외 설명](#neo4j-제외-설명)
- [커스터마이징](#커스터마이징)
- [보안](#보안)
- [유지보수](#유지보수)

## 시스템 요구사항

### 필수 소프트웨어
- Docker Desktop 20.10 이상
- Docker Compose 2.0 이상
- 최소 8GB RAM (권장: 16GB)
- 최소 20GB 디스크 공간

### 포트 요구사항
다음 포트가 사용 가능해야 합니다:
- `3306` - MySQL
- `9200` - Elasticsearch
- `2181` - Zookeeper
- `9092` - Kafka Broker
- `6379` - DataHub GMS API
- `6380` - DataHub Frontend UI

## 아키텍처

```
┌─────────────────────────────────────────────────────────────┐
│                    DataHub Frontend UI                      │
│                   (React, Port 6380)                         │
└───────────────────────┬─────────────────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────────────────┐
│                   DataHub GMS (API)                          │
│              (GraphQL + REST, Port 6379)                     │
└───┬──────────────┬──────────────┬──────────────┬────────────┘
    │              │              │              │
┌───▼────┐  ┌──────▼─────┐  ┌────▼──────┐  ┌───▼─────────┐
│ MySQL  │  │Elasticsearch│  │   Kafka   │  │  Zookeeper  │
│ :3306  │  │   :9200     │  │   :9092   │  │   :2181     │
└────────┘  └─────────────┘  └───────────┘  └─────────────┘
```

### 서비스 구성

#### Infrastructure Layer (인프라)
1. **MySQL 8.0** - 메타데이터 영구 저장소
2. **Elasticsearch 7.17** - 검색 인덱스 및 그래프 저장소
3. **Kafka + Zookeeper** - 이벤트 스트리밍

#### Application Layer (애플리케이션)
4. **DataHub GMS** - GraphQL Metadata Service (백엔드)
5. **DataHub Frontend** - React 기반 웹 UI

#### Setup Jobs (초기화 작업 - 1회 실행)
6. **mysql-setup** - 데이터베이스 스키마 생성
7. **elasticsearch-setup** - 인덱스 매핑 생성
8. **datahub-system-update** - 시스템 초기화

#### Optional Layer (선택사항)
9. **datahub-actions** - 관리형 수집 (프로파일로 비활성화됨)

### 시작 순서

```
Phase 1: Infrastructure 시작
  ├─ mysql, elasticsearch, zookeeper (병렬)
  └─ broker (zookeeper 대기)

Phase 2: Setup Jobs 실행 (1회)
  ├─ mysql-setup (mysql 헬스 대기)
  ├─ elasticsearch-setup (elasticsearch 헬스 대기)
  └─ datahub-system-update (모든 setup + broker 대기)

Phase 3: Application 시작
  ├─ datahub-gms (system-update 완료 대기)
  └─ datahub-frontend-react (gms 헬스 대기)

Phase 4: Optional Services (프로파일 활성화 시)
  └─ datahub-actions (gms + broker + elasticsearch 대기)
```

## 빠른 시작

### 1. 프로젝트 디렉토리로 이동

```bash
cd C:\Users\too32\Desktop\python\datahub-project
```

### 2. DataHub 시작

**기본 서비스만 시작 (actions 제외)**
```bash
docker-compose up -d
```

**actions 서비스 포함하여 시작**
```bash
# 먼저 actions 이미지 빌드
docker-compose build datahub-actions

# actions 프로파일과 함께 시작
docker-compose --profile actions up -d
```

### 3. 로그 모니터링

```bash
# 모든 서비스 로그
docker-compose logs -f

# 특정 서비스만
docker-compose logs -f datahub-gms
docker-compose logs -f datahub-frontend-react
```

### 4. 시작 확인

```bash
# 모든 서비스 상태 확인
docker-compose ps

# 예상 출력:
# NAME                          STATUS
# datahub-broker                Up (healthy)
# datahub-elasticsearch         Up (healthy)
# datahub-frontend-react        Up
# datahub-gms                   Up (healthy)
# datahub-mysql                 Up (healthy)
# datahub-zookeeper             Up
# datahub-system-update         Exit 0
# datahub-mysql-setup           Exit 0
# datahub-elasticsearch-setup   Exit 0
```

### 5. DataHub UI 접속

브라우저에서 http://localhost:6380 접속

**기본 자격증명:**
- 사용자명: `datahub`
- 비밀번호: `datahub`

### 6. 중지 및 삭제

```bash
# 서비스 중지 (데이터 유지)
docker-compose stop

# 서비스 및 컨테이너 삭제 (데이터 유지)
docker-compose down

# 모든 것 삭제 (볼륨 포함 - 주의!)
docker-compose down -v
```

## 서비스 접근

### 웹 인터페이스

| 서비스 | URL | 자격증명 |
|--------|-----|---------|
| DataHub UI | http://localhost:6380 | datahub / datahub |
| Elasticsearch | http://localhost:9200 | 없음 |

### API 엔드포인트

```bash
# DataHub GMS Health Check
curl http://localhost:6379/health

# Elasticsearch Cluster Health
curl http://localhost:9200/_cluster/health?pretty

# Elasticsearch Indices
curl http://localhost:9200/_cat/indices?v
```

### 데이터베이스 접근

```bash
# MySQL CLI
docker exec -it datahub-mysql mysql -u datahub -pdatahub datahub

# MySQL에서 데이터베이스 확인
docker exec -it datahub-mysql mysql -u datahub -pdatahub -e "SHOW DATABASES;"
```

### Kafka 모니터링

```bash
# Kafka 토픽 목록
docker exec datahub-broker kafka-topics --bootstrap-server localhost:9092 --list

# 특정 토픽 상세정보
docker exec datahub-broker kafka-topics --bootstrap-server localhost:9092 --describe --topic MetadataChangeEvent_v4
```

## 검증

배포 후 다음 단계를 통해 시스템을 검증하세요:

### 1. 서비스 상태 확인

```bash
docker-compose ps

# 모든 서비스가 "Up" 또는 "Exit 0" (setup job) 상태여야 함
```

### 2. DataHub UI 접근 테스트

- http://localhost:6380 접속
- datahub / datahub로 로그인
- 랜딩 페이지 정상 표시 확인

### 3. GMS 헬스체크

```bash
curl http://localhost:6379/health
# 예상 응답: {"status":"UP"}
```

### 4. Elasticsearch 인덱스 확인

```bash
curl http://localhost:9200/_cat/indices?v

# DataHub 인덱스 목록 표시되어야 함:
# corpuser, dataset, dataflow, datajob, dataplatform 등
```

### 5. MySQL 데이터베이스 확인

```bash
docker exec -it datahub-mysql mysql -u datahub -pdatahub -e "SHOW DATABASES;"

# 'datahub' 데이터베이스 존재 확인
```

### 6. Neo4j 부재 확인

```bash
# Neo4j 서비스 없음 확인
docker-compose ps | grep neo4j
# 결과: 없음

# GMS에 neo4j jar 없음 확인
docker exec -it datahub-gms ls /datahub/datahub-gms/lib/ | grep neo4j
# 결과: 없음
```

### 7. 메타데이터 수집 테스트

UI를 통해 간단한 데이터셋을 생성하거나 CLI로 메타데이터를 수집하세요:

```bash
# DataHub CLI 설치 (선택사항)
pip install acryl-datahub==1.3.0

# GMS 연결 테스트
datahub check metadata-service --url http://localhost:6379
```

### 8. 로그에서 오류 확인

```bash
# GMS 로그에서 Neo4j 관련 오류 없음 확인
docker-compose logs datahub-gms | grep -i error | grep -i neo4j
# 결과: 없음 (정상)

# 전체 오류 확인
docker-compose logs | grep -i error
```

## 문제 해결

### 서비스 시작 실패

**증상:** 컨테이너가 시작되지 않거나 계속 재시작

**해결방법:**
1. Docker 리소스 확인
   ```bash
   docker info | grep -i memory
   # 최소 8GB RAM 필요
   ```

2. 포트 충돌 확인
   ```bash
   # Windows
   netstat -ano | findstr "3306 9200 6379 6380"

   # 사용 중인 포트가 있으면 해당 프로세스 종료 또는 docker-compose.yml의 포트 변경
   ```

3. 로그 확인
   ```bash
   docker-compose logs <서비스명>
   ```

### Elasticsearch 헬스체크 실패

**증상:** elasticsearch 서비스가 healthy 상태가 되지 않음

**해결방법:**
1. 헬스체크 시간 증가 (docker-compose.yml)
   ```yaml
   healthcheck:
     start_period: 120s  # 60s에서 120s로 증가
   ```

2. 디스크 공간 확인
   ```bash
   df -h
   # Elasticsearch는 인덱스를 위한 충분한 공간 필요
   ```

3. 힙 메모리 조정 (저사양 시스템)
   ```yaml
   environment:
     ES_JAVA_OPTS: -Xms512m -Xmx512m  # 1g에서 512m로 감소
   ```

### GMS가 시작되지 않음

**증상:** datahub-gms 컨테이너가 시작 후 종료됨

**해결방법:**
1. datahub-system-update 성공 확인
   ```bash
   docker-compose logs datahub-system-update
   # "Upgrade succeeded" 메시지 확인
   ```

2. MySQL 연결 확인
   ```bash
   docker-compose logs mysql-setup
   # "Successfully set up DataHub database" 메시지 확인
   ```

3. Kafka 접근성 확인
   ```bash
   docker-compose logs broker
   # "started (kafka.server.KafkaServer)" 메시지 확인
   ```

### Frontend가 GMS에 연결되지 않음

**증상:** UI 접속 시 "Cannot connect to server" 오류

**해결방법:**
1. GMS 헬스 확인
   ```bash
   docker exec datahub-gms curl http://localhost:8080/health
   # {"status":"UP"} 응답 확인
   ```

2. 컨테이너 간 네트워크 확인
   ```bash
   docker network inspect datahub_network
   # datahub-gms와 datahub-frontend-react가 같은 네트워크에 있는지 확인
   ```

3. Frontend 로그 확인
   ```bash
   docker-compose logs datahub-frontend-react
   # GMS 연결 오류 메시지 확인
   ```

### 데이터 볼륨 문제

**증상:** 재시작 후 데이터가 사라짐

**해결방법:**
1. 볼륨 마운트 확인
   ```bash
   docker-compose config | grep -A 3 volumes
   # ./mysqldata, ./esdata 경로 확인
   ```

2. 디렉토리 권한 확인 (Linux/Mac)
   ```bash
   ls -la mysqldata esdata
   # 권한 문제 시 sudo chown -R 999:999 esdata
   ```

### 메모리 부족

**증상:** 서비스가 느리거나 OOM(Out of Memory) 오류

**해결방법:**
1. Java 힙 메모리 감소
   ```yaml
   # datahub-gms
   JAVA_OPTS: "-Xms512m -Xmx512m"  # 1g에서 512m로

   # datahub-frontend-react
   JAVA_OPTS: "-Xms256m -Xmx256m"  # 512m에서 256m로
   ```

2. Elasticsearch 힙 감소
   ```yaml
   ES_JAVA_OPTS: -Xms512m -Xmx512m
   ```

3. datahub-actions 비활성화
   ```bash
   # --profile actions 없이 시작
   docker-compose up -d
   ```

## Neo4j 제외 설명

### Neo4j는 DataHub 인프라가 아닙니다

많은 사람들이 Neo4j가 DataHub의 필수 구성 요소라고 생각하지만, **이는 사실이 아닙니다**:

- **DataHub는 Elasticsearch를 그래프 저장소로 사용합니다** (Neo4j 아님)
- Neo4j는 단지 **선택적 데이터 소스 커넥터**입니다
- docker-compose.yml에 Neo4j 서비스가 원래부터 없었습니다
- DataHub의 그래프 기능은 Elasticsearch로 완벽하게 작동합니다

### Neo4j 제외 방법

이 프로젝트에서 Neo4j를 제외한 방법:

1. **docker-compose.yml** - 제거할 Neo4j 서비스가 없음 ✓
2. **Dockerfile.actions** - `ACRYL_EXTRAS`에 neo4j 미포함
3. **requirements.txt** - `acryl-datahub[neo4j]` 사용 안 함

### 필요시 Neo4j 추가하기

나중에 Neo4j **데이터베이스**에서 메타데이터를 수집해야 하는 경우:

1. **Dockerfile.actions 수정**
   ```dockerfile
   ARG ACRYL_EXTRAS="oracle,mysql,postgres,elasticsearch,kafka,neo4j"
   ```

2. **이미지 재빌드**
   ```bash
   docker-compose build datahub-actions
   ```

3. **Neo4j 수집 레시피 작성** (recipe.yml)
   ```yaml
   source:
     type: neo4j
     config:
       uri: neo4j://your-neo4j-host:7687
       username: neo4j
       password: password

   sink:
     type: datahub-rest
     config:
       server: http://datahub-gms:8080
   ```

4. **수집 실행**
   ```bash
   datahub ingest -c recipe.yml
   ```

**중요:** 이는 Neo4j를 **데이터 소스**로 추가하는 것이지, DataHub 인프라에 Neo4j를 추가하는 것이 아닙니다.

## 커스터마이징

### 메모리 사용량 줄이기

저사양 시스템용 설정 (docker-compose.yml 수정):

```yaml
# Elasticsearch
environment:
  ES_JAVA_OPTS: -Xms512m -Xmx512m

# DataHub GMS
environment:
  JAVA_OPTS: "-Xms512m -Xmx512m"

# DataHub Frontend
environment:
  JAVA_OPTS: "-Xms256m -Xmx256m ..."

# Kafka Broker
environment:
  KAFKA_HEAP_OPTS: -Xms256m -Xmx256m
```

### 다른 데이터 소스 추가

**MySQL, PostgreSQL, Oracle 등:**

이미 지원됩니다. Dockerfile.actions의 `ACRYL_EXTRAS`에 포함되어 있습니다.

**S3, BigQuery, Snowflake 등:**

Dockerfile.actions 수정:
```dockerfile
ARG ACRYL_EXTRAS="oracle,mysql,postgres,elasticsearch,kafka,s3,bigquery,snowflake"
```

이미지 재빌드:
```bash
docker-compose build datahub-actions
```

### 인증 비활성화

개발 환경에서만 권장 (docker-compose.yml):

```yaml
datahub-gms:
  environment:
    METADATA_SERVICE_AUTH_ENABLED: "false"
```

### Elasticsearch SSL 활성화

프로덕션 환경용 (docker-compose.yml):

```yaml
datahub-gms:
  environment:
    ELASTICSEARCH_USE_SSL: "true"
    ELASTICSEARCH_USERNAME: "elastic"
    ELASTICSEARCH_PASSWORD: "your_password"
```

### 포트 변경

포트 충돌 시 (docker-compose.yml):

```yaml
# 예: MySQL 포트 변경
mysql:
  ports:
    - "13306:3306"  # 3306 대신 13306 사용
```

## 보안

### 개발 환경 (현재 설정)

이 프로젝트는 **개발/테스트** 용도로 설정되어 있습니다:

- ⚠️ 기본 비밀번호 사용 (datahub/datahub)
- ⚠️ SSL/TLS 암호화 없음
- ⚠️ Elasticsearch 인증 없음
- ⚠️ 디버깅용 포트 노출

### 프로덕션 환경 체크리스트

프로덕션 배포 전 **반드시** 다음을 수정하세요:

#### 1. 비밀번호 변경
```yaml
# MySQL
MYSQL_ROOT_PASSWORD: "strong_random_password"
MYSQL_PASSWORD: "strong_random_password"

# Frontend
DATAHUB_SECRET: "strong_random_secret_key"
```

#### 2. SSL/TLS 활성화
```yaml
# Elasticsearch
ELASTICSEARCH_USE_SSL: "true"

# Kafka (별도 설정 필요)
KAFKA_SSL_ENABLED: "true"
```

#### 3. 인증 강화
```yaml
# Elasticsearch
xpack.security.enabled: "true"

# DataHub (이미 활성화됨)
METADATA_SERVICE_AUTH_ENABLED: "true"
```

#### 4. 네트워크 분리
- 퍼블릭 인터넷 노출 금지
- VPN 또는 프라이빗 네트워크만 허용
- 방화벽 규칙 설정

#### 5. 시크릿 관리
- `.env` 파일 대신 시크릿 관리 도구 사용
  - AWS Secrets Manager
  - HashiCorp Vault
  - Kubernetes Secrets

#### 6. 관리형 서비스 고려
- AWS RDS (MySQL 대신)
- Amazon Elasticsearch Service
- Amazon MSK (Kafka 대신)

#### 7. 백업 전략
```bash
# MySQL 백업 (매일)
docker exec datahub-mysql mysqldump -u root -p datahub > backup_$(date +%Y%m%d).sql

# Elasticsearch 스냅샷 설정
# Elasticsearch 문서 참조
```

#### 8. 모니터링 추가
- Prometheus + Grafana
- DataDog, New Relic 등
- 로그 집계 (ELK Stack, Splunk)

## 유지보수

### 백업

#### MySQL 백업
```bash
# 전체 데이터베이스 백업
docker exec datahub-mysql mysqldump -u root -pdatahub datahub > datahub_backup.sql

# 복원
docker exec -i datahub-mysql mysql -u root -pdatahub datahub < datahub_backup.sql
```

#### Elasticsearch 스냅샷
Elasticsearch 스냅샷 리포지토리 설정 필요 (공식 문서 참조)

#### 설정 백업
```bash
# Git으로 버전 관리
git init
git add docker-compose.yml .env README.md
git commit -m "Initial DataHub configuration"
```

### 업데이트

#### DataHub 버전 업그레이드

1. 릴리스 노트 확인
   - https://github.com/datahub-project/datahub/releases

2. 백업 수행
   ```bash
   docker-compose down
   # 데이터 백업
   ```

3. 이미지 버전 변경 (docker-compose.yml)
   ```yaml
   image: acryldata/datahub-gms:v1.4.0  # 예시
   ```

4. 재시작
   ```bash
   docker-compose up -d
   ```

5. 마이그레이션 자동 실행 확인
   ```bash
   docker-compose logs datahub-system-update
   ```

### 로그 관리

#### 로그 보기
```bash
# 실시간 로그
docker-compose logs -f

# 특정 서비스
docker-compose logs -f datahub-gms

# 최근 100줄
docker-compose logs --tail 100 datahub-gms
```

#### 로그 크기 제한

docker-compose.yml에 추가:
```yaml
x-logging: &default-logging
  driver: "json-file"
  options:
    max-size: "10m"
    max-file: "3"

services:
  datahub-gms:
    logging: *default-logging
    # ...
```

### 성능 모니터링

#### 컨테이너 리소스 사용량
```bash
# 실시간 모니터링
docker stats

# 특정 컨테이너
docker stats datahub-gms datahub-frontend-react
```

#### Elasticsearch 클러스터 상태
```bash
curl http://localhost:9200/_cluster/health?pretty
curl http://localhost:9200/_cat/nodes?v
curl http://localhost:9200/_cat/indices?v&s=store.size:desc
```

#### MySQL 성능
```bash
# Slow query 확인
docker exec datahub-mysql mysql -u root -pdatahub -e "SHOW FULL PROCESSLIST;"

# 데이터베이스 크기
docker exec datahub-mysql mysql -u root -pdatahub -e "
SELECT table_schema AS 'Database',
  ROUND(SUM(data_length + index_length) / 1024 / 1024, 2) AS 'Size (MB)'
FROM information_schema.TABLES
GROUP BY table_schema;"
```

## 참고 자료

### 공식 문서
- DataHub 공식 문서: https://datahubproject.io/docs/
- DataHub GitHub: https://github.com/datahub-project/datahub
- DataHub Slack: https://datahubspace.slack.com/

### 주요 개념
- **GMS (GraphQL Metadata Service)**: DataHub의 백엔드 API
- **MCE (Metadata Change Event)**: 메타데이터 변경 이벤트
- **MAE (Metadata Audit Event)**: 메타데이터 감사 이벤트
- **PE (Platform Event)**: 플랫폼 이벤트
- **Entity**: 데이터셋, 사용자, 대시보드 등의 메타데이터 객체

### 지원
- GitHub Issues: https://github.com/datahub-project/datahub/issues
- Slack Community: https://datahubspace.slack.com/

## 라이선스

이 프로젝트는 DataHub의 설정 파일을 기반으로 하며, DataHub는 Apache 2.0 라이선스를 따릅니다.

## 버전

- DataHub: v1.3.0
- MySQL: 8.0-debian
- Elasticsearch: 7.17.13
- Kafka (Confluent): 7.4.0

---

**문제가 발생하면 먼저 [문제 해결](#문제-해결) 섹션을 확인하세요!**
