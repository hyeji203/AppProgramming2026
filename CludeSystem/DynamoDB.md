# AWS Auto Scaling & DynamoDB 복습정리

## 목차
1. [Auto Scaling](#auto-scaling)
2. [DynamoDB](#dynamodb)

---

## Auto Scaling

### 1. 스케일링(Scaling)이란?

**정의**: 애플리케이션 또는 시스템의 성능을 높이기 위해 컴퓨팅 리소스를 확장하거나 축소하는 것

요청이 많아질 때 처리할 수 있도록 서버를 늘리는 개념입니다.

### 2. 스케일 업 (Scale-Up, Vertical Scaling)

**개념**: 서버 한 대의 성능을 높이는 방식

#### 예시
- t3.nano → t3.2xlarge로 업그레이드
  - vCPU: 2개 → 8개 (4배 증가)
  - 성능: 4배 증가
  - 가격: USD 0.0065 → USD 0.416 (약 64배 증가!)

#### 장점
- 단순하고 설정이 쉬움

#### 단점
- 물리적인 한계 존재 (더 이상 업그레이드 불가)
- 재시작 필요성
- 하나의 서버에만 의존 → 장애 발생 시 위험

### 3. 스케일 아웃 (Scale-Out, Horizontal Scaling)

**개념**: 서버를 여러 대로 늘려서 처리 성능을 확장하는 방식

#### 장점
- 무중단 확장 가능
- 부하를 분산하여 처리 가능

#### 단점
- 복잡한 아키텍처
- Load Balancer(ELB) 등의 구성 필요

### 4. Auto Scaling이란?

**정의**: 트래픽 상황에 맞춰 서버 수를 자동으로 늘리거나 줄여주는 AWS 서비스

#### 특징
- 트래픽 증가 시 자동으로 인스턴스 증가
- 사용량 감소 시 자동으로 인스턴스 축소
- 리소스 비용 절감 + 고가용성 유지

### 5. Auto Scaling 구성 요소

#### 1) Launch Template (시작 템플릿)
새 인스턴스를 생성할 때 필요한 설정을 담고 있는 설계도

포함 내용:
- 어떤 AMI(이미지)로 만들지
- 인스턴스 타입 (예: t3.micro)
- 키 페어, 보안 그룹
- UserData 스크립트 (초기 셋팅 자동화)

#### 2) Auto Scaling Group (ASG)
인스턴스를 묶어서 관리하는 단위

설정값:
- **최소 용량 (Min Capacity)**: 줄어들 수 있는 하한선
- **원하는 용량 (Desired Capacity)**: 현재 운영하고 싶은 인스턴스 수
- **최대 용량 (Max Capacity)**: 늘어날 수 있는 상한선

```
최소 용량 ≤ 원하는 용량 ≤ 최대 용량
```

특징:
- 실제 인스턴스 수를 계속 모니터링하고 자동 조절
- Availability Zone 간 분산 가능

#### 3) Scaling Policy (스케일링 정책)
언제, 어떻게 서버 수를 조절할지에 대한 규칙

유형:
- **Target Tracking**: 평균 CPU 60% 유지처럼 목표 설정
- **Step Scaling**: CPU 70~80% → +1대, 80% 이상 → +2대
- **Scheduled Scaling**: 특정 시간에 확장 (예: 매일 오후 6시)

#### 4) CloudWatch 알람
지표를 감시하다가 스케일링 정책을 실행하는 역할

모니터링 항목:
- CPU 사용률
- 네트워크 트래픽
- 메모리 등

기능:
- 조건 충족 시 Scaling Policy 트리거
- 실시간 알람 + 로그 기록 가능

### 6. Auto Scaling 실습 요약

#### 시작 템플릿 생성 시 필요사항
```bash
#!/bin/bash
yum update -y
yum install -y httpd stress
systemctl enable httpd
systemctl start httpd
echo "Hello from Auto Scaling Instance (Shingu Univ)" > /var/www/html/index.html
```

#### ASG 설정 예시
- 원하는 용량: 2
- 최소 용량: 2
- 최대 용량: 2

#### 동적 크기 조정 정책 설정
- 정책 유형: Target Tracking Policy
- 지표 유형: 평균 CPU 사용률
- 대상 값: 20%
- 인스턴스 워밍업: 300초

#### 테스트 방법
```bash
stress --cpu 2 --timeout 6000
```

CPU 부하 발생 → Auto Scaling 동작 확인 → CPU 정상화 → 인스턴스 감소 확인

---

## DynamoDB

### 1. 데이터베이스 개요

#### RDBMS (Relational Database Management System)

**정의**: 데이터의 관계에 집중하여 정형화된 형식으로 데이터를 관리하는 DB 관리 시스템

특징:
- 행과 열로 구성된 2차원 테이블 기반
- 정형화된 스키마 형식으로 데이터 저장
- ACID 형태로 Transaction 처리

주요 AWS 서비스: RDS, Aurora, Redshift

### 2. ACID 란?

Transaction: 데이터베이스의 상태 변화를 수행하는 작업들을 묶은 단위

#### A - Atomicity (원자성)
- All or Nothing 원칙
- 전부 성공하거나 전부 실패해야 함
- 예: 내 계좌에서 돈 빠짐 + 친구 계좌에 돈 들어감 → 이 둘이 한세트

#### C - Consistency (일관성)
- 트랜잭션 수행 전과 후에 일관적으로 데이터가 올바른 상태 유지
- 실행 전후 데이터 상태가 논리적으로 맞아야 함

#### I - Isolation (독립성)
- 트랜잭션 간에는 서로 독립적으로 수행
- 동시에 여러 트랜잭션이 실행돼도 서로 간섭하지 않아야 함

#### D - Durability (지속성)
- 트랜잭션의 수행 결과는 영구적으로 데이터베이스에 반영
- 디스크에 기록되어야 함

### 3. NoSQL (Not Only SQL)

**정의**: 스키마 없이 다양한 형식의 데이터를 처리하는 데이터베이스 시스템

특징:
- 별도로 정해진 스키마가 없음
- 유연하게 데이터를 저장
- BASE 기반 처리

### 4. NoSQL 종류

#### 1) Key-Value Stores
```
Key: user:haeri:profile
Value: age=39,gender=f,interests=tech,finance,travel
```

#### 2) Document Database
JSON 형식과 비슷한 일종의 문서 형식으로 데이터 저장
```json
{
  "user_id": "u001",
  "name": "Haeri",
  "email": "haeri@example.com",
  "preferences": {
    "genre": ["tech", "finance"],
    "language": "ko"
  }
}
```

#### 3) Graph Database
데이터 간의 연결을 중심으로 데이터 저장

구성요소:
- **노드(Node)**: 사람
- **엣지(Edge)**: 관계 (친구, 팔로우 등)

예: SNS에서 사용 (각 사용자는 노드, 친구 관계는 엣지)

### 5. BASE

일반적으로 ACID에 비해 훨씬 느슨하고 유연한 모델

#### B - BAsically Available
- 가용성을 중심으로 처리
- 데이터를 다수 스토리지에 저장하여 접근 가능하게 유지

#### S - Soft-State
- 데이터베이스의 상태는 느슨하고 유연함
- 확정된 상태로 계속 유지하지 않고 자연스럽게 원하는 상태로 수렴

#### E - Eventual Consistency
- 일관성이 바로 확보되지 않음
- 시간이 지나서언젠가 일관적인 상태로 수렴

### 6. RDBMS vs NoSQL 비교

| 항목 | RDBMS | NoSQL |
|------|-------|-------|
| **데이터 형식** | 정해진 스키마로 데이터 관리 | 자유로운 데이터 형식 |
| **데이터 처리** | ACID | BASE |
| **확장성** | 확장 어려움 | 비교적 분산 처리가 쉬움 |
| **쿼리 복잡도** | 복잡한 쿼리 수행 가능 | 비교적 간단한 쿼리만 수행 가능 |
| **AWS 서비스** | RDS, Aurora, Redshift | DynamoDB, DocumentDB, MemoryDB 등 |

### 7. DynamoDB 테이블 생성

#### 필수 정보
- **테이블 이름**: 고유한 이름 설정
- **파티션 키**: 항목을 구분하는 고유 ID

### 8. Partition Key (파티션 키)

**역할**: 모든 테이블에는 반드시 하나의 파티션 키가 있어야 함

#### 기능
- 각 항목의 고유 ID 역할
- 항목(Item)을 구분하고 저장 위치를 정하는 기준 키
- 같은 파티션 키 값끼리는 같은 물리 저장소 파티션에 묶임

#### 동작 원리
```
파티션 키 → 해시(Hash) 처리 → 숫자로 변환
예: minji01 → 해시 → 983248123912 → Partition A에 저장
```

#### Hash의 개념
- 문자나 데이터를 고정된 길이의 "숫자"로 바꿔주는 계산 방식
- 입력 글자수가 많든 적든 정해진 길이 (64자리/256비트) 생성

#### 장점
- 분산 저장으로 성능 향상
- 성능 균형 유지
- 확장성 좋음

### 9. DynamoDB 데이터 입력

#### JSON 형식 예시
```json
{
  "user_id": { "S": "haeri05" },
  "product_name": { "S": "무선 이어폰" },
  "category": { "S": "디지털" },
  "reason": { "S": "최근 블루투스 기기 검색" },
  "timestamp": { "S": "2025-05-11T21:00:00" },
  "price": { "N": "89000" },
  "brand": { "S": "소니" },
  "color": { "S": "블랙" },
  "rating": { "N": "4.7" }
}
```

#### 데이터 타입
- **S**: String (문자열)
- **N**: Number (숫자)

### 10. Sort Key (정렬 키)

**문제점**: 파티션 키만 사용하면 같은 사용자의 여러 항목 저장 불가

**해결책**: Sort Key 추가

#### 예시
- 파티션 키: user_id
- 정렬 키: timestamp

#### timestamp 형식
- DynamoDB는 날짜 타입이 없음
- ISO 8601 형식 사용: "2025-05-11T21:00:00"
- 의미: "날짜/시간"이지만, 타입은 문자열로 취급
- 장점: 문자열로도 시간순 정렬 가능

#### 특징
- 같은 파티션 키를 가진 항목들을 정렬 키로 구분
- 같은 사용자의 여러 활동 기록을 시간순으로 저장/조회 가능

### 11. DynamoDB 실습 요약

#### 테이블 1: 기본 테이블
- **이름**: sgu-202500-user-likes
- **파티션 키**: user_id
- **문제**: 같은 사용자의 여러 항목 저장 불가 (덮어쓰기됨)

#### 테이블 2: 정렬 키 추가
- **이름**: sgu-202500-user-likes-time
- **파티션 키**: user_id (문자열)
- **정렬 키**: timestamp (문자열, ISO 8601 형식)

#### 데이터 삽입 예시
```json
{
  "user_id": { "S": "jihoon07" },
  "timestamp": { "S": "2025-05-12T10:15:00" },
  "product_name": { "S": "스탠리 텀블러" }
}
```

#### 데이터 조회 및 정렬
- 쿼리를 통해 특정 user_id의 데이터 조회 가능
- timestamp 기준으로 자동 정렬
- 시간순으로 사용자의 활동 추적 가능

---

## 핵심 요점 정리

### Auto Scaling
- ✅ 스케일 업(수직): 성능 좋지만 비쌈, 한계 존재
- ✅ 스케일 아웃(수평): 더 경제적, Load Balancer 필요
- ✅ Auto Scaling: 자동으로 트래픽에 대응
- ✅ 4가지 구성: Launch Template, ASG, Scaling Policy, CloudWatch

### DynamoDB
- ✅ NoSQL Key-Value Store
- ✅ 파티션 키: 항목 구분 및 저장 위치 결정
- ✅ 정렬 키: 같은 파티션 내에서 항목 정렬 가능
- ✅ BASE 모델로 동작 (즉시 일관성 보장 안 함)
- ✅ 대규모 확장에 유리