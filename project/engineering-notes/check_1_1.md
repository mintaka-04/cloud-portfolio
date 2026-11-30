# v1.1 남은 작업 메모

v1.1 investigation 중 아직 작성하지 않은 문서 2개와 보고서 사실 오류 수정 1건의 초안. 지금까지 합의한 내용 기준.

- 전제: v1.1 테스트 당시 Worker는 1개 (v2.0 개선 배경 기준)
- 코드 기준: `moodot_clone` `c4dc18a` (SQS 도입 커밋) 이후의 `main.py`, `worker.py`, `pipeline.py`
- 면접 질문은 넣지 않음

---

## 1. CPU포화해소원인.md

분류: A · 지금 이해한 것

### 기존 판단

- SQS를 도입해 요청을 안정적으로 수용할 수 있게 되었고, 그 결과 CPU 포화와 인스턴스 장애가 사라졌다고 생각함.

### 코드 확인

- Main은 Realtime 이벤트를 수신한 뒤 SQS에 메시지를 전달함 (`send_to_sqs`).
- Worker는 SQS에서 메시지를 한 개씩 가져와(`MaxNumberOfMessages=1`) 처리하고 삭제함.
- v1.1부터 Main에서는 기존 Pipeline을 호출하지 않음. LLM 호출이 Main에서 빠짐.

### 발견한 것

- SQS 도입만으로 Worker의 실제 처리량이 증가한 것은 아님.
- 작업이 프로세스 내부에 쌓이는 대신 SQS에 적체되도록 구조가 변경됨.
- Worker가 메시지를 하나씩 가져오는 Pull 방식으로 변경되어, 프로세스 내부에 작업이 무제한으로 쌓이는 구조를 피할 수 있었음.
- CPU 포화는 사라졌지만 SQS Backlog는 계속 증가했음. 시스템이 부하를 받아들이는 방식은 개선됐지만 Worker의 처리 능력 자체는 개선되지 않았음.

### 추가로 이해한 것: to_thread의 영향 (v1.1 코드 구조에 한정)

- Main은 v1.1부터 Pipeline을 호출하지 않으므로 to_thread의 영향을 받는 경로가 없음.
- Worker는 SQS 폴링 루프만 실행하고, 이벤트 루프에서 다른 비동기 작업을 함께 처리하지 않음.
- 따라서 v1.1 구조에서는 to_thread 적용 여부가 CPU 사용률 변화에 영향을 줄 경로가 코드상 확인되지 않았음.

---

## 2. 메시지처리안정성.md

분류: B · 아쉬운 점

### 주제 A. 실패 처리

- `process_emotion`은 내부에서 예외를 처리(로그만 남김)하고 반환함.
- 이후 Worker는 메시지를 삭제함.
- 따라서 처리 실패가 발생해도 Visibility Timeout 만료 후 재전달되는 SQS의 구조를 활용하지 못함.
- 재시도가 없었던 것은 아님. 실패하면 `processed=False`가 남아, Main의 `process_missed_emotions`가 나중에 SQS로 다시 전송함.
- 즉 재시도를 SQS가 아니라 DB 폴링(5분마다, 1분 넘게 `processed=False`인 기록 최대 10건)에 의존하는 구조였음.

### 주제 B. 중복 처리

- 위의 DB 폴링이 재시도 경로이자 중복 전송 경로이기도 함.
- SQS Backlog가 1분 넘게 밀려 있으면, 아직 Queue에서 대기 중인 기록도 `processed=False`이므로 다시 전송될 가능성이 있음.
- `process_emotion`은 시작할 때 `processed` 여부를 다시 확인하지 않고, intervention 저장에도 원본 기록과 연결하는 키나 UNIQUE 제약이 없음.
- 중복 처리 여부를 확인하거나 방지하는 멱등성 구조가 부족했음.
- 실제로 중복 처리가 발생했는지는 당시 데이터가 없어 확인할 수 없음.

### 주제 C. Visibility Timeout

- SQS 메시지는 수신 후 Visibility Timeout 동안 다른 Consumer에게 보이지 않음.
- 처리 시간이 Visibility Timeout보다 길면 메시지가 다시 노출되어 다른 Consumer가 가져갈 수 있음.
- v1.1은 Worker가 1개이고 메시지를 한 번에 1개씩 순차 처리하므로, 처리 도중 같은 메시지를 다시 가져갈 주체가 없어 영향이 제한적임.
- Worker를 여러 개로 늘리면 문제가 될 수 있었음 (v2.0 이후).
- 당시 Queue 설정과 실제 처리 시간은 확인하지 못했으므로, 중복 수신이 발생했다고 단정하지 않음.

### 주제 D. DLQ

- 메시지 처리 실패가 반복되는 경우 DLQ로 격리하는 방식을 고려할 수 있었음.
- 당시 DLQ 설정 여부는 Queue 설정 자료가 없어 확인할 수 없으므로 미확인으로 기록.

### 주제 E. SQS 이전 구간

- SQS에 들어간 이후의 메시지는 Queue에 보관됨.
- 하지만 Realtime 이벤트 수신부터 SQS 전송까지는 여전히 Main 프로세스에 의존함. SQS 전송 실패 시에는 로그만 남김.
- Main 프로세스가 Realtime 수신과 복구용 DB 폴링을 모두 담당하므로, Main이 중단되면 이벤트 수신과 복구 작업이 함께 멈춤.
- DB에 원본 기록이 남아 있으므로 유실이 아니라 지연이며, 컨테이너 재시작(`--restart always`) 후 `initial_check`가 복구를 시작함. 다만 복구 속도는 5분에 10건으로 제한됨.
- v3.0의 "Realtime 기반 이벤트 트리거 제거"와 연결되는 부분.

---

## 3. 보고서 사실 오류 수정 (`versions/v1.1.js`)

### ① 아키텍처 설명의 Rule Engine 위치 (`v1.1.js:17`)

- 현재: "Main은 Supabase Realtime을 통해 데이터를 수신한 뒤 Rule Engine에 따라 AI 처리가 필요한 작업을 SQS에 등록합니다."
- 코드: Main은 모든 이벤트를 판단 없이 SQS에 전송함. Rule Engine은 Worker의 `process_emotion` 안에서 실행됨. ECS 전환(06-02) 전까지 Main에 Rule Engine이 들어간 커밋은 없음.
- 수정 방향: Main은 수신한 이벤트를 SQS에 등록하고, Worker가 Rule Engine 판단과 LLM 처리를 수행한다는 내용으로 정정.

### ② 다이어그램의 EC2 배포 구조 (`assets/images/bottleneck_experiments/v2/v2-diagram.png`)

- 현재: Main과 Worker가 EC2 두 대로 그려져 있음.
- 실제: `cd.yml`이 같은 인스턴스(`EC2_INSTANCE_ID` 하나)에 컨테이너로 배포함. v1.1 CPU 그래프도 v1.0과 같은 인스턴스 하나임.
- 수정 방향: EC2 한 대 안에 Main 컨테이너와 Worker 컨테이너가 있는 구조로 다이어그램 수정.
