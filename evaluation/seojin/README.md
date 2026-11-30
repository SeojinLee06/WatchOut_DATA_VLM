# 테스트 영상 100개 다중 카메라 평가

개발에서 선택한 B5→B4 예측과 다른 카메라의 저장된 예측을 같은 영상 ID에서 비교했다. 동일 장소·날짜에서 시작 시각이 가까운 카메라를 연결한다. 실제 사용한 입력의 범위는 영상별 CSV의 has_B0, has_B1, has_observe에 기록했다.

## 실행

Python 3.9 이상에서 검수 정답과 모델 출력 파일을 준비한 뒤 실행한다. 추가 패키지는 필요 없다.

```sh
python WatchOut_ensemble.py --final final.jsonl --b0 B0_A_inference.jsonl --b1 B1_B_inference.jsonl --observe observe.jsonl --gt test100_GT_reviewed.csv --count 100 --out results_new
```

`--out` 아래에 실행 시각이 붙은 폴더가 생기고, 그 안에 `per_video.csv`, `owner_queue.csv`, `summary.json`이 저장된다. `--gt`를 주면 `test{count}_metrics.csv`도 함께 저장된다. 없는 보조 파일(`--b0`, `--b1`, `--observe`)은 생략할 수 있으며, 생략하면 후속 단계 점수가 달라진다.

## 결과

검수 영상 100개 중 이상 72개, 정상 28개였다. 단일 카메라의 이상 경보는 19/72, 사건 유형 micro-F1은 28.6%였다. 같은 영상에서 저장 예측을 결합한 후속 분석에서는 경보 39/72, 경보 F1 70.3%, 유형 micro-F1 50.9%, macro-F1 46.4%, 정상 오탐 0/28이었다. 이 결과는 같은 테스트를 재사용한 사후 비교다.

- per_video.csv — 영상별 단계별 예측 및 근거 카메라
- owner_queue.csv — 경보 영상 39개를 같은 시간대로 묶은 점주 검토 목록 16건
- test100_metrics.csv — 단계별 채점 결과. F1은 0~1 범위

## 다른 담당분 추가 (예: 수빈 150개)

같은 스크립트를 `--count 150`으로 실행하고, 결과를 `evaluation/<이름>/results/`에 같은 파일명으로 둔다.

```sh
python evaluation/seojin/WatchOut_ensemble.py --final final.jsonl --b0 B0_A_inference.jsonl --b1 B1_B_inference.jsonl --observe observe.jsonl --gt test150_GT_reviewed.csv --count 150 --out results_new
```

```
evaluation/soobin/
├── README.md
└── results/
    ├── per_video.csv
    ├── owner_queue.csv
    └── test150_metrics.csv
```

`--final`에는 `final.jsonl`, `final_per_video_blind.csv`, 결과 ZIP 중 하나를 넣는다. GT 열 이름이 `reviewed_class`가 아니면 `--gt-column`으로 지정한다. 담당분 점수는 각 폴더에 따로 두고, 250개 통합 점수는 두 결과를 같은 기준으로 다시 채점해 별도로 기록한다.
