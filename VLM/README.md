# Video VLM 추론

Qwen3-VL 기반으로 16개 프레임을 입력해 CCTV 이상행동을 분석한 실제 추론 코드와 실험 산출물을 정리합니다.

## 모델·실행 환경

- 모델: `Qwen3-VL-8B-Instruct`
- Apple Silicon 실행 계열: MLX-VLM
- 작업 기록에 사용된 4-bit 모델: `mlx-community/Qwen3-VL-8B-Instruct-4bit`

모델 가중치와 실행 환경은 저장소에 포함하지 않습니다. 실제 추론은 Mac Studio 로컬 환경에서 수행했습니다.

## 코드

기존 VLM 코드는 이 디렉터리 루트에 있습니다.

- `run_vlm.py`: 전체 영상 입력 추론
- `run_vlm_b2.py`: 이벤트 후보 구간 입력 추론
- [`validation/validate_vlm_output.py`](validation/validate_vlm_output.py): 출력 JSON, 시간, 근거 frame 검증

외장 SSD에서 확인한 Mac Studio 실행본은 [`scripts/macstudio/`](scripts/macstudio/)에 있습니다.

- `run_vlm.py`, `run_vlm_b2.py`: Mac Studio 실행 계열
- `run_vlm_batch.py`: 공통 배치 추론
- `run_vlm_batch_B4B5.py`, `run_vlm_batch_soobin_B4B5.py`, `run_vlm_batch_soobin_B6.py`: B4/B5/B6 실행 변형
- `select_frames_b2b3.py`: 균등 8장 + 변화량 8장 프레임 선택
- `check_b2b3.py`: 선택 프레임의 열림·순서·중복·해시 검증
- `merge_vlm_inputs_500.py`, `prepare_training_74.py`: 입력 통합·준비 보조 코드

동일한 이름의 실행본을 덮어쓰지 않고 경로별로 보존한 이유는 실험 시점에 따라 프롬프트 라벨과 입력 구조가 달랐기 때문입니다.

## 실험 구성

| 실험 | 입력 | 목적 |
|---|---|---|
| B0 | 전체 영상 균등 16프레임 | 기본 기준선 |
| B1 | 같은 프레임 계열 + 구조화 프롬프트 | 프롬프트 비교 |
| B2 | 이벤트 후보 구간 입력 | 후보 구간 기반 추론 |
| B3 | B2 입력 + 다른 구조화 프롬프트 | 프롬프트 비교 |
| B4/B5 | dev·smoking·missing 세부 실험 | 프롬프트·입력 변형 비교 |
| B6 | theft/normal 비교 및 변형 | 추가 비교 실험 |

B2/B3의 프레임 선택 방식은 [`README_B2B3.md`](README_B2B3.md)에 실제 작업 문서로 보존했습니다.

## 입력·결과 기록

- [`experiments/dev80/`](experiments/dev80/): dev80 실험 매니페스트, 입력 JSON, B0 결과 JSONL
- [`experiments/selection_750/`](experiments/selection_750/): 750개 분할에서 생성한 B2/B3·B4/B5 입력과 요약
- [`evaluation/results/`](evaluation/results/): Mac Studio 및 B4/B5/B6 JSONL 결과와 평가 CSV

실제 결과 파일은 모델 성능을 새로 계산한 예시가 아니라 외장 SSD에 저장되어 있던 실행 산출물입니다.

## 기본 실행 형태

실행 코드는 로컬 입력 경로와 모델 환경을 요구합니다. 실제 작업에서 사용한 기본 형태는 다음과 같습니다.

```bash
python VLM/scripts/macstudio/run_vlm_batch.py \
  --input <local-input-json> \
  --dataset-root <local-dataset-root> \
  --prompt-dir VLM/prompts \
  --prompt A \
  --experiment B0 \
  --split dev \
  --output <local-result>.jsonl
```

먼저 `--dry-run` 또는 `--limit 1`로 경로와 프레임 로딩을 확인해야 합니다. 저장소의 공개용 JSON은 경로가 상대화되어 있으므로 실제 데이터 루트에 맞게 연결합니다.

## 출력 검증

모델 출력의 JSON 구조가 유효하다는 것과 사건 판단이 실제 영상에서 맞다는 것은 다릅니다. 구조 검증은 [`validation/README.md`](validation/README.md)로, 사건 정확도·근거·오탐은 [`evaluation/README.md`](evaluation/README.md)의 평가 흐름으로 구분합니다.
