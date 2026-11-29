# 생성 산출물과 공개 범위

`data/`에는 원본 데이터가 아니라 외장 SSD의 WatchOut 작업에서 생성된 메타데이터·검증 리포트·입력 매니페스트를 보존합니다.

## 포함된 산출물

| 위치 | 내용 |
|---|---|
| `manifests/processed/` | 300개 이상행동 전처리의 프레임·이벤트·segment·검토 CSV와 VLM 입력 JSON |
| `manifests/400/` | 이상행동 300개 + 정상행동 100개 입력·초기 평가 산출물 |
| `manifests/normal/` | 정상행동 선별 및 프레임 메타데이터 |
| `manifests/selection_750/` | 750개 선별·분할·dev/test·B4/B5 준비 CSV |
| `manifests/existing_video_ids_400.csv` | 신규 선별 때 중복 제거에 사용한 기존 ID 목록 |
| `../validation/artifacts/` | 데이터셋 무결성 검증 리포트 |

## 경로 정리

외장 SSD에 있던 절대경로는 공개용 복사본에서 다음처럼 정리했습니다.

```text
/Volumes/.../WatchOut_dataset/videos/theft/...
→ dataset/videos/theft/...
```

파일 내용의 행·열·시간·라벨은 유지하고, 저장장치 이름과 사용자 컴퓨터 경로만 제거했습니다. 따라서 저장소의 매니페스트를 실제 추론에 사용할 때는 로컬 데이터 루트에 맞게 경로를 연결해야 합니다.

## 포함하지 않은 것

- MP4, XML, JPG 및 추출 프레임
- AI-Hub 압축 파일
- 외장 SSD의 원본 폴더 구조와 절대경로

이 저장소의 CSV/JSON은 실제 작업 결과를 설명하기 위한 공개용 산출물이며, 원본 데이터의 재배포본이 아닙니다.
