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

