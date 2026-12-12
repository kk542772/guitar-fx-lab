# Guitar FX Lab

웹 기반 디지털 기타 이펙터 구현 및 신호 분석

- 과목: 경희대학교 전자공학과 소프트웨어랩 (2026학년도 2학기 Term Project)
- 학번 / 이름: 2024105765 / 허여은
- 개발 형태: 개인 프로젝트
- GitHub: https://github.com/kk542772/guitar-fx-lab

## 1. 프로젝트 목적

수업에서 배운 사인파 생성, WAV 파일 처리, 이산 컨볼루션을 활용하여 기타 음원에 디지털 이펙터를 적용하는 웹 프로그램을 구현하였다. Overdrive, Distortion, Delay를 직접 구현하고, 처리 전후의 소리와 파형 및 주파수 스펙트럼을 비교한다. 또한 WAV 입출력 오차, Gain별 총고조파왜율(THD), Delay 시간 오차를 측정하여 구현 결과를 정량적으로 검증한다.

## 2. 개발 환경 및 실행 방법

- Windows, Microsoft Edge (Chrome에서도 실행 가능한 웹 표준 기반)
- HTML, CSS, JavaScript / Windows 메모장
- Git Bash, GitHub
- HTML Canvas 및 Web Audio API 사용
- 별도 라이브러리 설치, 서버 실행, 빌드 과정 불필요

### 실행 방법

1. 제출 ZIP 파일의 압축을 해제한다.
2. `src/index.html`을 Edge 또는 Chrome으로 연다. GitHub 저장소에서는 최상위 `index.html`을 실행한다.
3. `WAV 파일 업로드`로 `data/guitar_clean.wav`를 선택하거나, `220Hz 사인파 생성`, `임펄스 테스트 신호 생성` 버튼을 이용한다.
4. Clean, Overdrive, Distortion, Delay 중 하나를 선택하고 파라미터를 설정한 뒤 `Apply Effect`를 누른다.
5. 원본 재생과 처리음 재생으로 소리를 비교하고, 파형과 FFT 스펙트럼을 확인한다. `최대 진폭 주변 20ms 확대`를 이용하면 Clipping의 형태를 자세히 볼 수 있다.
6. `Run Experiment`를 누르면 필수 정량 실험 3종이 자동 실행된다. 기타 WAV를 업로드한 상태에서는 기타 음원 비교 실험도 함께 실행된다.
7. 필요에 따라 WAV, CSV, PNG 그래프를 다운로드한다. `Reset Settings`는 이펙터 설정을 기본값으로 되돌리며, 변경된 설정은 `Apply Effect`를 다시 눌러 반영한다.

지원 음원 형식은 16-bit PCM WAV(Mono/Stereo)이며, Stereo는 좌우 채널 평균으로 Mono 변환한다. THD 실험은 저장된 WAV를 업로드하는 대신 프로그램의 사인파 생성 버튼을 사용하고, Delay 측정은 임펄스 생성 버튼을 사용한다.

## 3. 주요 기능 및 구현 원리

| 기능 | 구현 방법 |
|---|---|
| WAV 입출력 | DataView로 RIFF/WAVE 헤더 및 PCM 데이터를 직접 읽고 작성 |
| 테스트 신호 생성 | 220Hz 사인파 및 단일 임펄스 생성 |
| Clean | 입력 신호 복사 |
| Overdrive | tanh 함수를 이용한 Soft Clipping, Gain 1~8 |
| Distortion | ±1 진폭 제한을 이용한 Hard Clipping, Gain 1~8 |
| Delay | 지연 신호와 원본의 가중합, 100~500ms / Mix 0~50% |
| 파형 분석 | Canvas 전체 파형 및 최대 진폭 주변 20ms 확대 |
| 주파수 분석 | 4096-point Radix-2 FFT, Hann Window, 단측 진폭 스펙트럼 |
| THD 분석 | 사인·코사인 투영으로 기본파 및 2~9차 고조파 진폭 계산 |
| 자동 실험 | WAV 오차, Gain별 THD, Delay 오차, 기타 음원 Peak/RMS/길이 |
| 결과 저장 | 처리음 WAV, 실험 CSV, 비교 그래프 PNG |

핵심 신호처리 수식은 다음과 같다. x[n]은 입력, y[n]은 출력, G는 Gain이다.

- 사인파: x[n] = A × sin(2πfn/fs)
- Overdrive: y[n] = tanh(G × x[n])
- Distortion: y[n] = max(-1, min(1, G × x[n]))
- Delay: y[n] = (1-m) × x[n] + m × x[n-D]
  - m = Mix / 100, D = round(fs × Delay_ms / 1000)
  - 임펄스 응답 h[n] = (1-m)δ[n] + mδ[n-D]와의 이산 컨볼루션으로 해석할 수 있다.
  - 마지막 Echo를 보존하기 위해 출력 길이를 입력 길이보다 D 샘플 늘린다.
- THD(2~9차): sqrt(A2² + A3² + ... + A9²) / A1 × 100 (%)
  - A1은 기본파 진폭, A2~A9는 각 고조파 진폭이다.

모든 이펙터는 원본 입력 배열을 변경하지 않고 새로운 출력 배열을 생성한다. 재생 음량 조절은 분석 데이터에 영향을 주지 않는다.

### 수업 내용과의 연계

| 강의 | 프로젝트 적용 |
|---|---|
| 1-1강 사인파 및 샘플링 | 테스트 사인파 생성 |
| 1-2강 WAV 파일 | WAV 헤더 처리, PCM 변환 및 입출력 |
| 8강 1차원 이산 컨볼루션 | Delay의 임펄스 응답 및 신호 합성 |
| 13강 Git·바이브코딩 | 기능별 개발, AI 활용, Git 커밋 및 검증 |

FFT, THD 및 Clipping은 신호 분석과 음색 변화를 비교하기 위해 추가로 적용하였다.

## 4. 실험 결과

아래 수치는 제출 폴더의 `results/experiment_results.csv`에 기록된 최종 측정 결과이다.

### 4-1. WAV 입출력 정확도

실험 조건: 44,100Hz, 220Hz, 2초, 진폭 0.5, 88,200 samples.

| 측정 항목 | 결과 |
|---|---:|
| 최대 절대 오차 | 0.000015258789 |
| RMSE | 0.000008891061 |
| LSB 기준 최대 오차 | 0.5 LSB |
| 입력 및 복원 샘플 수 일치 | YES |
| 성공 기준 (1 LSB 이하) | PASS |

16-bit PCM의 1 LSB는 1/32768이다. 실수 신호를 정수로 변환하는 과정에서 양자화 오차가 발생하지만 허용 기준 이내임을 확인하였다. 별도의 임펄스 검증에서도 최대 오차 1 LSB를 확인하였다.

### 4-2. Gain에 따른 THD 비교

실험 조건: 동일한 220Hz 사인파, 진폭 0.5, 44,100Hz, 2초, 2~9차 고조파.

| Gain | Overdrive THD (%) | Distortion THD (%) |
|---:|---:|---:|
| 1 | 1.961782 | 0.000000 |
| 2 | 6.706482 | 0.000000 |
| 3 | 12.240055 | 15.297758 |
| 4 | 17.340613 | 23.247806 |
| 5 | 21.613504 | 27.982581 |
| 6 | 25.064750 | 31.215607 |
| 7 | 27.826146 | 33.572452 |
| 8 | 30.041970 | 35.331944 |

Clean THD는 약 1.21 × 10⁻⁷%이며, 표의 0.000000은 반올림한 값이다. Gain 1~2에서는 입력 최대 진폭과 Gain의 곱이 1 이하이므로 Hard Clipping이 발생하지 않는다. Gain 3 이상에서는 Hard Clipping의 THD가 Soft Clipping보다 높게 나타났다. Gain 8에서 두 방식의 THD 차이는 약 5.29%p이다.

Clean THD 0.1% 미만, Distortion Gain 1의 THD 0.1% 미만, Gain 4의 THD 5% 이상 및 두 이펙터의 Gain별 비감소 경향을 모두 충족하였다.

![Gain별 THD 비교](results/graphs/thd_comparison.png)

### 4-3. Delay 정확도

실험 조건: 44,100Hz, 2초 단일 임펄스, Mix 30%.

| 설정 시간 (ms) | 측정 시간 (ms) | 오차 (ms) | 지연 샘플 수 |
|---:|---:|---:|---:|
| 100 | 100 | 0 | 4,410 |
| 200 | 200 | 0 | 8,820 |
| 300 | 300 | 0 | 13,230 |
| 400 | 400 | 0 | 17,640 |
| 500 | 500 | 0 | 22,050 |

설정값을 그대로 출력하지 않고 실제 출력 배열에서 원본 임펄스와 Echo 위치를 탐색하였다. 모든 조건에서 시간 오차가 0ms로, 성공 기준인 1 sample 이하(약 0.02268ms)를 충족하였다.

개발 과정에서 Mix 30%와 50%도 별도로 검증하였다. Mix 30%에서는 Dry 0.7 / Wet 0.3, Mix 50%에서는 Dry 0.5 / Wet 0.5로 이론값과 일치하였다.

![Delay 정확도](results/graphs/delay_verification.png)

**필수 자동 실험 최종 결과: 3/3 PASS**

### 4-4. 기타 음원 적용 결과

최종 입력: `data/guitar_clean.wav` (44,100Hz, 16-bit PCM, Mono, 5.4초).
초기 개발에 사용한 음원의 진폭이 작아 낮은 Gain에서 Hard Clipping이 잘 나타나지 않았으므로, 최종 입력은 Peak 약 0.9의 음원을 사용하였다.

| 이펙터 | Peak | RMS | 재생 시간 (초) |
|---|---:|---:|---:|
| Clean | 0.899994 | 0.137291 | 5.4 |
| Overdrive Gain 8 | 0.999999 | 0.606732 | 5.4 |
| Distortion Gain 8 | 1.000000 | 0.683585 | 5.4 |
| Delay 300ms / Mix 30% | 0.635916 | 0.102743 | 5.7 |

Peak와 RMS는 WAV 저장 전 실수 배열에서 측정한 값이다. 저장된 16-bit PCM 음원에서는 양자화 때문에 미세한 차이가 발생할 수 있다.

Overdrive와 Distortion은 최대 진폭과 RMS가 증가하였으며, Distortion은 ±1 진폭 제한이 나타났다. Delay는 원본보다 13,230 samples, 즉 0.3초 길어졌다. RMS는 신호의 실효 진폭으로, 청감상의 음량과 완전히 동일한 지표는 아니다.

![기타 Distortion 확대 파형](results/graphs/guitar_distortion_waveform.png)

## 5. 개발 중 문제점 및 개선

- 초기 기타 입력의 Peak가 약 0.128479로 작아 Gain 4를 적용해도 최대 진폭이 1을 넘지 않았다. 최종 입력의 Peak를 높이고 대표 비교 조건을 Gain 8로 통일하여 Clipping을 관찰하기 쉽게 하였다.
- 처음 20ms를 고정 확대하면 음원 앞부분의 무음만 표시되었다. 최대 절대 진폭 위치를 탐색하여 주변 20ms를 자동 확대하고, 입력과 출력에 동일한 시간 구간을 적용하도록 개선하였다.
- 단계별 추가 코드에서 발생한 중복 함수, 미구현 함수, 임시 기능 활성화 플래그를 제거하였다. 최종 코드는 단일 HTML 파일과 단일 script 블록으로 통합하고 핵심 알고리즘에 한국어 주석을 작성하였다.

## 6. 파일 구성

제출 파일의 주요 구조는 다음과 같다.

```text
TP_2024105765_허여은/
├── README.md
├── AI_LOG.md
├── src/
│   └── index.html
├── data/
│   ├── guitar_clean.wav
│   ├── test_sine.wav
│   └── test_Impulse.wav
└── results/
    ├── app_screenshot.jpeg
    ├── experiment_results.csv
    ├── audio/
    │   ├── guitar_overdrive_G8.wav
    │   ├── guitar_distortion_G8.wav
    │   └── guitar_delay_300ms_mix30.wav
    └── graphs/
        ├── sine_overdrive_waveform.png
        ├── sine_overdrive_spectrum.png
        ├── sine_distortion_waveform.png
        ├── sine_distortion_spectrum.png
        ├── impulse_delay_waveform.png
        ├── guitar_overdrive_waveform.png
        ├── guitar_overdrive_spectrum.png
        ├── guitar_distortion_waveform.png
        ├── guitar_distortion_spectrum.png
        ├── guitar_delay_waveform.png
        ├── thd_comparison.png
        └── delay_verification.png
```

계획서, 발표자료 및 발표 영상·대본은 과제 지정 양식과 폴더 구조에 따라 별도로 포함한다. GitHub에서는 개발 과정 확인 및 웹 배포를 위해 `index.html`을 저장소 최상위에 둔다.

## 7. AI 활용 및 개발 과정

ChatGPT를 코드 생성, 개발 계획, 오류 수정 및 검증에 활용하였다. 생성된 코드는 Windows 메모장에 반영하고 브라우저 실행 및 Console 테스트로 확인하였다. Git의 기능별 커밋으로 개발 과정을 기록하였다.

| 단계 | AI 활용 내용 |
|---|---|
| STEP 1 | 프로젝트 구조 설계 및 HTML/CSS 화면 구성 |
| STEP 2 | WAV 입출력 및 테스트 신호 생성 구현 |
| STEP 3 | Overdrive 및 Distortion 알고리즘 구현 |
| STEP 4 | Delay 이펙터 및 지연 시간 측정 구현 |
| STEP 5 | 파형 시각화, FFT 및 THD 계산 구현 |
| STEP 6 | 정량적 자동 실험 및 CSV/PNG 저장 기능 구현 |
| STEP 7 | 실제 기타 음원 적용, 입력 진폭 및 파형 확대 문제 개선 |
| STEP 8 | 중복 코드 제거, 한국어 주석 작성 및 문서 정리 |

AI가 생성한 코드를 직접 실행하고 다음 방법으로 검증하였다.

- WAV 변환 전후 샘플을 비교하여 최대 오차 1 LSB 이하 확인
- Clipping 수식과 실제 출력 파형 비교
- Gain 1~8에 따른 THD 변화 측정
- 임펄스의 실제 출력 위치를 탐색하여 Delay 시간 및 Mix 검증
- 실제 기타 음원의 처리 결과 및 청감 비교
- 코드 정리 전후 실험 결과의 일치 여부 확인

개발 과정에서 발견한 입력 진폭 부족 및 무음 구간 확대 문제를 분석하고 개선하였다. 단계별 개발 과정과 수정 사항은 GitHub 커밋 이력으로 관리하였다.

## 8. 한계 및 향후 개선 방향

- 실시간 기타 입력 대신 저장된 WAV 파일에 효과를 적용하는 오프라인 방식이다.
- 실제 아날로그 이펙터 회로를 재현한 것이 아니라 수학적 Clipping 모델을 사용한다.
- 16-bit PCM WAV만 지원하고 Stereo 입력은 Mono로 변환한다.
- 한 번에 하나의 이펙터만 적용할 수 있으며 Delay는 단일 Echo만 생성한다.
- FFT 주파수 분해능은 44,100 / 4096 ≈ 10.7666Hz이다. 220Hz 사인파의 최대 FFT bin이 약 215.332Hz로 나타나는 것은 이러한 분해능의 한계 때문이다.
- 입력 음원의 진폭에 따라 이펙터의 왜곡 효과가 달라진다. 특히 Distortion은 입력 진폭과 Gain의 곱이 1을 초과해야 Hard Clipping이 발생하므로, 진폭이 작은 음원에서는 왜곡 효과가 충분히 나타나지 않을 수 있다.
- 이를 개선하기 위해 최종 실험에서는 입력 기타 음원의 최대 진폭을 약 0.9로 조정하였다. 향후 입력 Gain 조절 및 자동 정규화 기능을 추가하면 다양한 입력 음원에 대응할 수 있다.
- THD는 프로그램에서 생성한 순수 테스트 사인파의 Clean 및 Clipping 출력만 평가한다. 기타 WAV의 THD와 일반 기타 WAV의 Delay 실측값은 N/A로 표시한다. 향후 주파수 추정 및 상호상관을 활용한 분석, 실시간 처리, 여러 이펙터의 연속 적용으로 확장할 수 있다.

## 9. 참고 자료 및 입력 음원 출처

- 소프트웨어랩 2026학년도 2학기 강의자료
  - 1-1강: 사인파 생성 및 샘플링
  - 1-2강: WAV 파일 입출력
  - 8강: 1차원 이산 컨볼루션
  - 13강: GitHub 및 바이브 코딩

- `test_sine.wav`, `test_Impulse.wav`
  - 프로젝트에서 구현한 자체 신호 생성 기능을 이용하여 생성하였다.

- `guitar_clean.wav`
  - 제작자: 허여은 (본인 직접 녹음)
  - 전처리: 16-bit PCM WAV, 44,100Hz, Mono 형식으로 변환하고 최대 진폭을 약 0.9로 조정하였다.
  - 이용 조건: 본 프로젝트의 실험, 과제 제출 및 GitHub 공개에 사용한다.

- `results/audio/`의 출력 음원은 입력 음원에 프로젝트에서 구현한 이펙터 알고리즘을 적용하여 생성하였다.

---

GitHub: https://github.com/kk542772/guitar-fx-lab
