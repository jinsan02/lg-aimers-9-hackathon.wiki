# LG Aimers 9기 · 투구 제구 예측 · 설계와 검증

## 데이터 구조

투수와 시즌 → 누적 지표 → 당해 시즌 차분 → 행별 예측. 이 그림은 기능을 설명하는 논리 데이터 구조입니다.

```mermaid
flowchart LR
    N0["투수와 시즌"] --> N1["누적 지표"] --> N2["당해 시즌 차분"] --> N3["행별 예측"]
```

## 데이터 흐름

```mermaid
flowchart LR
    N0["통산 누적"] --> N1["전 시즌과 차분"] --> N2["경기 시점 특성"] --> N3["행별 확률"]
```

asof 누적 기록에서 전 시즌 값을 빼 당해 시즌 특성을 복원합니다. 추론 시 행 독립성 조건을 유지한 채 예측값을 제출 형식으로 정리합니다.

## 어디서 확인할 수 있나

| 단계 | 구현·기록 |
|---|---|
| 누적값 차분 | [src/compute_delta.py](https://github.com/jinsan02/lg-aimers-9-hackathon/blob/3382409ee33f9d94d055149ebfcdc96785a3f735/src/compute_delta.py) |
| 예측 구성 | [docs/img/architecture.svg](https://github.com/jinsan02/lg-aimers-9-hackathon/blob/3382409ee33f9d94d055149ebfcdc96785a3f735/docs/img/architecture.svg) |
| 제출 생성 | [make_submission.py](https://github.com/jinsan02/lg-aimers-9-hackathon/blob/3382409ee33f9d94d055149ebfcdc96785a3f735/make_submission.py) |

## 검증 결과와 범위

최종 212위/1,090팀. 대회가 테스트셋 전체를 공개 평가에 사용해 Public과 Private 점수가 같았습니다.

[기존 상세 문서](https://github.com/jinsan02/lg-aimers-9-hackathon/blob/3382409ee33f9d94d055149ebfcdc96785a3f735/README.md)

## 결과를 다시 확인하는 방법

같은 투구 한 행을 단독 입력으로 실행한 값과 전체 테스트셋에서 그 행의 값을 비교합니다. 시즌 경계에서는 어느 기록이 그 경기 전에 만들어졌는지도 확인합니다.
