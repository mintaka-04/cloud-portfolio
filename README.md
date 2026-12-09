# AWS 기반 비동기 처리 아키텍처의 병목 분석 및 DB Connection Capacity 최적화

k6 부하 테스트로 병목을 단계적으로 찾고, 리소스 확장만으로 해결되지 않는 문제를 애플리케이션 처리 구조와 DB 접근 구조까지 추적해 개선한 과정을 기록한 클라우드 인프라 포트폴리오입니다.

**👉 포트폴리오 사이트: https://cloud-portfolio-lyart.vercel.app/project/bottleneck_experiments/**

![최종 아키텍처 (v4.0 ~ v5.1)](assets/images/bottleneck_experiments/v7/v7-diagram.png)

## Project

| | |
|---|---|
| 서비스 | Moodot: 사용자의 기록을 저장하고, Rule 판단에 따라 OpenAI API로 AI 메시지를 생성하는 서비스. AI 처리는 API 요청과 분리된 비동기 Worker에서 수행 |
| 팀 | 3인 팀 프로젝트 |
| 담당 | AWS Infrastructure / Performance: AWS 아키텍처 개선, k6 부하 테스트, CloudWatch 병목 분석, ECS/RDS 설정 조정 |
| 기간 | 약 4개월 |
| 코드 | [mintaka-04/moodot_infra](https://github.com/mintaka-04/moodot_infra): API 서버, AI Worker, Dockerfile, GitHub Actions CI/CD, k6 부하 테스트 스크립트 |

**Tech Stack**: AWS ECS Fargate · Auto Scaling · SQS/DLQ · RDS PostgreSQL · ALB · ACM · CloudWatch · Python (asyncio, asyncpg) · k6 · GitHub Actions

## Key Results

| 검증 | 결과 |
|---|---|
| 표준 점진적 부하 테스트 (10 → 30 → 50 → 100 VU, 14.5분) | API 요청 에러율 **0%** (총 29,288건) |
| Soak Test (50 VU, 30분, v5.0과 동일 조건) | RDS Connection FATAL **2,576건 → 0건** |
| OpenAI Rate Limit 대응 (Semaphore + Retry) | TPM RateLimit 로그 **1,522 → 24**, RPM RateLimit 로그 **1,184 → 19** |

## Engineering Journey

| 버전 | 문제 | 개선 |
|---|---|---|
| v1.0 ~ v1.1 | 단일 EC2 Worker CPU 99% 포화 | SQS 도입, Main / Worker 분리 |
| v2.0 ~ v3.2 | Realtime DB 처리 지연, PGRST003 Pool Timeout | ECS Fargate · Auto Scaling, Queue 기반 이벤트 처리, asyncpg · CTE 적용 → Supabase Nano DB 자원 한계 확인 후 AWS RDS 이전 결정 |
| v4.0 ~ v4.3 | OpenAI Rate Limit, Auto Scaling 정책 간 반복 증감 | Semaphore 기반 동시성 제어 + Retry, Rule Worker Scale-in 기준을 Sent로 변경 |
| v5.0 ~ v5.1 | Soak Test에서 Connection 고갈 (FATAL 2,576건) | pg_stat_activity 모니터링 추가, ECS Task 수와 Connection Pool 조정 (이론상 최대 126 → 64, max_connections 79) |

버전별 문제 발생 → 원인 분석 → 실험 → 개선 과정은 [Engineering Log](https://cloud-portfolio-lyart.vercel.app/project/bottleneck_experiments/log.html)에 정리되어 있습니다.

## Limitations

- AI 작업은 OpenAI RPD 제한으로 Queue 적체가 남아 있습니다. API 에러율 0%는 요청 접수 기준이며, 표준 부하 테스트에서 ai-queue에 최대 11,227건이 쌓였습니다.
- VU는 실제 사용자 수가 아닙니다. 각 VU는 요청 2건 후 1초 대기를 반복하며, 표준 부하 테스트의 평균 처리량은 약 34 req/s입니다.
- 백업·복구, 장애 대응, DLQ 재처리, IaC 기반 재현성은 설계 범위에 넣지 않았습니다. 운영 관점의 한계와 개선 방향은 사이트의 [Operations Retrospective](https://cloud-portfolio-lyart.vercel.app/project/bottleneck_experiments/)에 정리했습니다.
- AWS 프리티어 종료 후 비용 발생을 방지하기 위해 인프라 리소스는 중지 또는 삭제했습니다. 모든 수치는 테스트 당시 수집한 지표와 로그를 기준으로 합니다.

## Repository Structure

```
.
├── index.html                          # 사이트 진입점 (메인 페이지로 리다이렉트)
├── project/
│   ├── bottleneck_experiments/
│   │   ├── index.html                  # 메인: 프로젝트 요약 · Key Results · Retrospective
│   │   ├── diagrams.html               # 버전별 아키텍처 다이어그램
│   │   ├── log.html                    # 버전별 엔지니어링 로그 (v1.0 ~ v5.1)
│   │   ├── results.html                # 최종 검증 (부하 테스트 · Soak Test)
│   │   └── versions/                   # 버전별 상세 기록 데이터
│   └── engineering-notes/              # AWS 아키텍처 관점 재검토 노트
└── assets/images/                      # 다이어그램 · CloudWatch · k6 캡처
```
