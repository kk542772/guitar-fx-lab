\# AI 활용 내역



\## STEP 1. HTML 뼈대 코드 작성



\- 사용 도구: Claude (코드 생성), ChatGPT (개발 계획 및 프롬프트 설계)

\- 활용 목적: 웹 프로그램의 기본 UI 및 JavaScript 함수 구조 설계

\- 프롬프트 구성: 역할, 맥락, 요청, 제약, 출력 형식의 5가지 요소 적용

\- 구현 범위: HTML/CSS 인터페이스, 상태 변수, 함수 선언 및 TODO 주석

\- 검증 방법: Chrome에서 직접 실행하고 개발자 도구 Console 확인

\- 검증 결과: (실제 확인 후 작성)

\- 추가 수정 사항: (실제 수정한 내용 작성)



\## STEP 2. WAV 입출력 및 테스트 신호 생성



\- 사용 도구: Claude, ChatGPT

\- 연계 강의: 1-1강 사인파 및 샘플링, 1-2강 WAV

\- 구현 내용: WAV 헤더 및 PCM 데이터 처리, 사인파와 임펄스 생성, Web Audio API를 이용한 재생 및 정지, Clean 모드, WAV 다운로드

\- 검증 방법: 브라우저 실행, WAV 다운로드 및 재업로드, Console을 이용한 샘플 수와 최대 입출력 오차 측정

\- 검증 결과: 44,100Hz, 88,200 samples, 2초 확인. 최대 절대 오차 0.000030517578125(1 LSB)로 성공 기준 충족.

\- 추가 검증: ChatGPT를 이용한 JavaScript 문법 검사 및 WAV 변환 함수 테스트

\- 한계: 현재 16-bit PCM WAV만 지원하며 스테레오 입력은 모노로 변환함.



\## STEP 3. Overdrive 및 Distortion 구현



\- 사용 도구: Claude, ChatGPT

\- 활용 목적: 비선형 신호처리를 이용한 디지털 기타 이펙터 구현

\- 핵심 구현: Math.tanh()를 이용한 Soft Clipping, Math.min() 및 Math.max()를 이용한 Hard Clipping

\- 수정 사항: IMPLEMENTED\_EFFECTS 활성화, Clean 전용 검증 분리, 출력 신호 유효성 검사, 적용된 이펙터 설정 표시

\- 검증 방법: 이론적 Clipping 출력값과 실제 함수 출력값 비교, 출력 샘플 수 및 최대 절대 진폭 측정

\- 검증 결과:

&#x20; - Gain 4에서 입력 0.5의 Overdrive 출력: 0.964028

&#x20; - Gain 4에서 입력 0.5의 Distortion 출력: 1.000000

&#x20; - Gain 8에서 Overdrive 최대 절대 진폭: 0.999329

&#x20; - Gain 8에서 Distortion 최대 절대 진폭: 1.000000

&#x20; - 입력 및 출력 샘플 수: 88200개

&#x20; - 원본 배열 변경 없음 확인

&#x20; - JavaScript 문법 검사 통과

\- 한계: 실제 아날로그 기타 이펙터 회로를 모델링한 것이 아니라 수학적 Clipping 모델을 적용한 방식임.



\## STEP 4. Delay 및 1차원 컨볼루션 구현



\- 사용 도구: ChatGPT (Claude 사용량 제한으로 코드 생성 도구 변경)

\- 연계 강의: 8강 1차원 이산 컨볼루션

\- 구현 내용: Dry/Wet Mix, 단일 Echo, 출력 신호 길이 확장, 임펄스 기반 지연 시간 측정

\- 검증 환경: Windows, Microsoft Edge, 개발자 도구 Console

\- 검증 결과:

&#x20; - Delay 100, 200, 300, 400, 500ms에서 측정 오차 0ms

&#x20; - 300ms 설정 시 지연 샘플 수 13230개, 출력 샘플 수 101430개

&#x20; - 실제 300ms 신호에 250ms의 비교 기준을 입력했을 때 오차 50ms, 상대 오차 20% 검출

\- 한계: 단일 Echo만 지원하며 일반 기타 음원의 지연 시간 자동 추정은 제외함.



\## STEP 5. 파형, FFT 및 THD 분석 구현



\- 사용 도구: ChatGPT

\- 구현 목적: 이펙터 적용 전후의 신호 변화 및 왜곡 정도 정량화

\- 구현 내용: Canvas 파형 출력, 20ms 확대, 4096-point Radix-2 FFT, Hann Window, 2\~9차 고조파 THD 계산

\- 검증 환경: Windows, Microsoft Edge

\- 실제 검증 결과:

&#x20; - Clean THD: 약 1.2117e-7%

&#x20; - Gain 4 Overdrive THD: 17.340613%

&#x20; - Gain 4 Distortion THD: 23.247806%

&#x20; - Gain 8 Overdrive THD: 30.041970%

&#x20; - Gain 8 Distortion THD: 35.331944%

&#x20; - FFT 최대 피크 주파수: 215.33203125Hz

&#x20; - FFT 주파수 분해능: 10.7666015625Hz

&#x20; - Gain 증가에 따른 THD 증가 경향 확인

\- 개선 사항: 확대 파형의 일부 선 끊김 현상 발견. 다음 단계에서 시각화 방식 개선 예정.

\- 한계: FFT의 유한한 주파수 분해능으로 인해 실제 주파수와 피크 위치 간 오차가 발생함. 일반 기타 음원의 THD는 평가 대상에서 제외함.



\## STEP 6. 정량적 자동 실험 및 결과 저장



\- 사용 도구: ChatGPT

\- 활용 목적: 정량적 실험 자동화 및 결과 분석 자료 생성

\- 구현 내용:

&#x20; - WAV 입출력 최대 절대 오차 및 RMSE 측정

&#x20; - Gain 1\~8의 Overdrive 및 Distortion THD 비교

&#x20; - Delay 100\~500ms 정확도 검증

&#x20; - 실제 기타 WAV의 Peak, RMS 및 재생 시간 비교

&#x20; - 실험 결과 CSV 다운로드

&#x20; - 파형, 스펙트럼, THD 및 Delay 그래프 PNG 다운로드

\- 개선 사항: 확대 파형의 연속선 출력 및 진폭 경계 잘림 개선

\- ChatGPT 검증 결과:

&#x20; - 필수 실험 3/3 PASS

&#x20; - WAV 최대 오차 0.5 LSB

&#x20; - WAV RMSE 약 8.8911e-6

&#x20; - Gain 8 Overdrive THD 30.041970%

&#x20; - Gain 8 Distortion THD 35.331944%

&#x20; - Delay 시간 오차 0ms

&#x20; - CSV 및 THD/Delay 그래프 다운로드 정상

\- 사용자 환경 검증 결과: (실제 실행 후 작성)

\- 한계: 일반 기타 음원은 THD 측정 대상에서 제외하고 Peak, RMS 및 재생 시간을 비교함.



\## STEP 7. 최종 UI 개선 및 프로그램 검증



\- 사용 도구: ChatGPT

\- 활용 목적: 프로그램 안정성 및 사용 편의성 개선, 최종 정량적 검증

\- 구현 내용: Reset Settings 버튼, 사용 방법 및 평가 기준 안내, 임펄스 FFT 분석 제한 안내, Version 1.0 구성

\- 검증 환경: Windows, Microsoft Edge

\- 실제 검증 결과:

&#x20; - 사인파 WAV 입출력 최대 오차: 0.5 LSB

&#x20; - 임펄스 WAV 입출력 최대 오차: 1.0 LSB

&#x20; - 두 신호 모두 88200 samples 및 44100Hz 유지

&#x20; - Delay 100, 250, 500ms에서 Mix 30%, 50% 검증

&#x20; - Mix 30%에서 Dry 0.7, Wet 0.3 확인

&#x20; - Mix 50%에서 Dry 0.5, Wet 0.5 확인

&#x20; - Delay Mix 검증 6개 조건 모두 PASS

\- 미완료 항목: 실제 기타 WAV 적용 및 청감 비교, 최종 결과 음원 저장

\- 한계: 실시간 기타 입력 미지원, 16-bit PCM WAV 지원, 단일 Echo, 이펙터 동시 적용 미지원, FFT 주파수 분해능 제한







