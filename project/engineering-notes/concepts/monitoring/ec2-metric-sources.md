# EC2 메트릭을 수집하는 두 주체

EC2 인스턴스의 CPU, 메모리 같은 정보를 재는 주체는 둘이다. 어느 쪽이 잰 값인지에 따라 수집 간격, 설정 위치, 장애 시 동작이 다르다.

| | ① EC2 기본 메트릭 | ② CloudWatch Agent 메트릭 |
|---|---|---|
| 누가 재나 | AWS가 인스턴스 **밖**에서 (하이퍼바이저 수준) | 내가 설치한 Agent가 인스턴스 **안**(OS)에서 |
| 설치 | 필요 없음. 인스턴스를 띄우면 자동 | 직접 설치하고 설정 파일 작성 |
| 네임스페이스 | `AWS/EC2` | `CWAgent` |
| 대표 메트릭 | `CPUUtilization`, 네트워크, 디스크 I/O, `StatusCheckFailed` | `mem_used_percent`, 디스크 사용률, 프로세스별 지표(procstat) |
| 수집 간격 | 기본 모니터링 **5분** / 세부 모니터링(Detailed Monitoring) **1분** | Agent 설정 파일의 `metrics_collection_interval` (기본 60초) |
| 간격 바꾸는 곳 | EC2 콘솔에서 세부 모니터링 켜기/끄기 | Agent 설정 파일 |

## 왜 둘로 나뉘나

AWS는 인스턴스 밖에서 vCPU가 얼마나 바빴는지는 알 수 있지만, OS 안에서 메모리를 얼마나 쓰는지는 알 수 없다. 그래서 메모리처럼 OS 내부 정보가 필요하면 Agent를 설치해야 한다.

## 기억할 점

- **서로 별개의 측정기다.** Agent의 수집 주기를 바꿔도 `CPUUtilization`(AWS/EC2)의 간격은 바뀌지 않는다. CPU를 1분 단위로 보려면 EC2 세부 모니터링을 켜야 한다.
- **장애 시 동작이 다르다.** 인스턴스 자원이 고갈되면 인스턴스 안에서 도는 Agent도 영향을 받아 수집이 끊길 수 있다. 밖에서 재는 `CPUUtilization`은 그 상황에서도 계속 기록된다.
- 그래서 장애 판단에는 밖에서 재는 지표(`CPUUtilization`, `StatusCheckFailed_System`, `StatusCheckFailed_Instance`)가 더 믿을 만하다.

## Moodot에서

- v1.0: 과부하 시점에 SSM 접속이 안 되면서 `mem_used_percent`(CWAgent)는 끊겼지만, `CPUUtilization`(AWS/EC2)은 계속 기록됐다.
- v1.1: 보고서는 "CloudWatch Agent의 메트릭 수집 주기를 5분에서 1분으로 변경"이라고 썼지만, 실린 CPU 그래프는 `CPUUtilization`(AWS/EC2)이고 1분 간격이다. 그래프 기준으로는 EC2 세부 모니터링이 켜져 있었던 것으로 보인다(당시 설정 자료로는 확인하지 못함).
