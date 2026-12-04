<div align="center">

# 🍳 JARVIS

### 인터넷 없이, 보드 한 대에서 — 온디바이스 음성 스마트 주방 어시스턴트

**"자비스, 1번 화구 약하게."** 한마디로 주방 장치를 움직이고,<br>
과열·자리 비움 같은 위험은 **사람보다 먼저** 알아차려 끈다.

<br>

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![Orange Pi](https://img.shields.io/badge/Orange_Pi_5_Plus-RK3588-FF6F00?style=flat-square)
![llama.cpp](https://img.shields.io/badge/llama.cpp-GGUF_q8__0-000000?style=flat-square)
![Qwen3](https://img.shields.io/badge/Qwen3--0.6B-LoRA-6E40C9?style=flat-square)
![SenseVoice](https://img.shields.io/badge/STT-SenseVoice-0A7BBB?style=flat-square)
![YOLOv8n](https://img.shields.io/badge/YOLOv8n-RKNN_NPU-00FFFF?style=flat-square)
![MQTT](https://img.shields.io/badge/MQTT-Mosquitto-660066?style=flat-square&logo=eclipsemosquitto&logoColor=white)
![Unity](https://img.shields.io/badge/Unity-Virtual_Kitchen-000000?style=flat-square&logo=unity&logoColor=white)
![Tests](https://img.shields.io/badge/tests-1,262-2ea44f?style=flat-square)

<br>

<img src="docs/assets/readme/web_demo.png" width="88%" alt="웹 시연 화면 — 들은 말, 함수 토큰, 안전 판정, 응답 시간">

<sub>보드가 들은 말 → LLM 함수 토큰 → Safety Guard 판정 → 가상 주방 실행 → 응답 시간을 실시간으로 보여 주는 시연 화면</sub>

</div>

<br>

## 📊 한눈에 보기

> 모든 수치는 **Orange Pi 5 Plus (RK3588) 보드 실측** (2026-11-17). 측정 조건·커밋은 [METRICS](docs/METRICS.md)에 남아 있다.

| 🎯 명령 해석 정확도 | 🎙️ 실제 마이크 명령 | ⚡ 말 끝 → 장치 동작 | 🔁 30분 연속 구동 | 🛡️ 위험 명령 통과 | 👁️ 사람 감지 |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **91.6%** | **20 / 20** | **1.3 s** | **75 / 75** | **0%** | **18 ms** |
| 목표 90% · test 474문장 | 처음 듣는 새 녹음 | 서비스 8개 동시 | 제어 실패 0 · 멈춤 0 | Guard 후 0/8 | NPU · CPU 대비 11배 |

<br>

## 💡 왜 만들었나

혼자 가게를 보는 사장님은 조리하고, 손님을 받고, 계산까지 한다. 반죽 묻은 손으로 스위치를 만지고, 불을 켜 둔 채 자리를 비우다 사고가 난다.

| 필요한 것 | JARVIS의 답 |
|---|---|
| 손을 쓰지 않는 조작 | 장치 8종(화구 2 · 튀김기 · 후드 · 조명 · 에어컨 · 선풍기 · 음악) 켜기·끄기·세기·타이머 + 결제 요청을 **음성으로** |
| 사람이 놓친 위험 | 온도 + 사람 유무 + 장치 상태를 함께 보고 **과열 · 방치를 경고하고 자동 차단** |
| 끊기지 않는 안전 · 프라이버시 | 받아쓰기 · LLM · 사람 감지를 **모두 보드 안에서** — 인터넷이 끊겨도 차단은 되고, 가게 안 음성·영상은 밖으로 나가지 않는다 |

실물 가스·220V 대신 **Unity 가상 주방**을 보드에 MQTT로 연결해 시연한다 ([결정 기록](docs/decisions/2026-10-05-virtual-kitchen-demo.md)).

<br>

## 🎬 결과물

<table>
<tr>
<td width="58%"><img src="docs/assets/readme/unity_kitchen.png" alt="Unity 가상 주방"></td>
<td width="42%"><img src="docs/assets/readme/board_setup.jpg" alt="Orange Pi 5 Plus 보드 실측 환경"></td>
</tr>
<tr>
<td align="center"><sub><b>Unity 가상 주방</b> — 보드의 명령으로 장치가 움직이고, 실행 확인·온도·생존 신호를 돌려준다</sub></td>
<td align="center"><sub><b>보드 실측 환경</b> — Orange Pi 5 Plus · 핀마이크 · USB 사운드카드 · 스피커</sub></td>
</tr>
</table>

<br>

## 🏗️ 아키텍처

서비스 하나 = 프로세스 하나. 모든 서비스는 **로컬 MQTT** 위에서 [정해진 형식](docs/architecture/interfaces.md)의 메시지만 주고받는다.

```mermaid
flowchart LR
    MIC["🎙️ 마이크"] --> AUDIO["audio_svc<br/>VAD → STT · 호출어"]
    AUDIO -- stt/text --> LLM["llm_svc<br/>Qwen3-0.6B LoRA<br/>llama.cpp · CPU"]
    LLM -- llm/function_call --> GUARD{{"safety_guard<br/>허용 · 거절 · 확인"}}
    AUDIO -. "멈춰 · 불 났어<br/>(LLM 우회)" .-> GUARD

    KITCHEN["🖥️ Unity 가상 주방"] -- "화면" --> VISION["vision_svc<br/>YOLOv8n · NPU"]
    KITCHEN -- "온도 · 장치 상태" --> GW["kitchen_gw"]
    VISION -- vision/objects --> FUSION["fusion_svc<br/>State Machine"]
    GW -- sensor/reading --> FUSION
    FUSION -- fusion/state --> GUARD

    GUARD -- control/command --> GW
    GW -- "kitchen/cmd" --> KITCHEN
    GUARD -- guard/decision --> TTS["🔊 TTS 응답 · 경고"]

    classDef safe fill:#dcf5ea,stroke:#0f9d6b,color:#0f1b2d
    classDef ai fill:#dbe7ff,stroke:#2563eb,color:#0f1b2d
    class GUARD,FUSION safe
    class LLM,AUDIO,VISION ai
```

### 🛡️ 안전은 LLM에 맡기지 않는다 — 3계층

| 계층 | 위치 | 하는 일 | LLM 의존 |
|---|---|---|:---:|
| **L2 · Safety Guard** | 보드 | 상태를 보고 명령 허용·거절, 결제는 10초 안 "네"일 때만, 상황 인식이 3초 끊기면 가열 켜기 거절 | ❌ |
| **L1 · 자동 차단** | 보드 | 240°C 이상이면 그 장치만 OFF, 사람 없이 60초면 가열 OFF (10초 주의 → 30초 경고) | ❌ |
| **L0 · 자체 차단** | 가상 주방 | 보드 생존 신호 3초 끊김 · 265°C면 스스로 가열 OFF — 보드가 멈춰도 동작 | ❌ |

LLM은 말을 명령으로 **바꾸기만** 하고, 실행 여부는 결정론적 규칙이 정한다 ([결정 기록](docs/decisions/2026-10-02-llm-literal-guard-decides.md)).

<br>

## 🔧 핵심 기술

<details open>
<summary><b>① SUDA 방식 함수 토큰 — 작은 모델이 빠르고 확실하게 끝나는 출력 형식</b></summary>

<br>

산업체 멘토 **마음AI**의 SUDA에서 배운 함수 토큰 방식을 이식했다. JSON을 통째로 생성하는 대신 짧은 토큰으로 출력하고, 보드가 검증해 JSON 명령으로 바꾼다.

```text
사용자      "자비스, 후드 세게 해 줘"
LLM 출력    <jarvis_3>(target=hood, level=3)<jarvis_end>
버스 명령   {"action": "SET_LEVEL", "target": "hood", "level": 3}
```

- 출력 토큰이 적어 생성이 빠르고, 끝 토큰으로 종료가 확실하다
- 함수 14개 · 장치 8종을 스키마로 검증하고, 틀리면 **규칙 파서로 대체** → 규칙 위반 12건 → 0건

</details>

<details open>
<summary><b>② 작은 모델 + 우리 데이터 — 2B 프롬프트보다 0.6B 미세 조정</b></summary>

<br>

| 모델 | 명령 해석 (test 474) | 비고 |
|---|:---:|---|
| Qwen3.5-2B 프롬프트만 | 44.5% | Mac 참고 |
| 규칙 파서 (기준선) | 82.5% | |
| Qwen3-0.6B **LoRA v4** | 86.9% | Mac 참고 |
| **보드 GGUF q8_0 + 규칙 대체** | **91.6%** | 보드 · 1건 666 ms |

- 기획 시트 → Seed · Paraphrase → train 2,198 / val 508 / test 474 데이터 파이프라인 ([training/llm](training/llm/README.md))
- 8비트 양자화: **1.2 GB → 639 MB**, f16과 정확도 같음

</details>

<details open>
<summary><b>③ 온디바이스 자원 배치 — NPU · CPU를 겹치지 않게</b></summary>

<br>

| 일 | 위치 | 보드 실측 |
|---|---|---|
| 사람 감지 YOLOv8n INT8 | **NPU** | 18 ms (CPU 210 ms), CPU 모델과 판단 25/25 일치 |
| 명령 해석 LLM | CPU 4스레드 | 1건 666 ms |
| 받아쓰기 SenseVoice | CPU | CER 10.6% · RTF 0.047 |
| 전체 8개 서비스 30분 | — | 메모리 최대 2.3 GB / 16 GB · 팬 없이 최고 73°C · 속도 저하 없음 |

</details>

<br>

## 🧯 문제 해결 기록

실제로 부딪힌 문제와, 숫자로 확인한 해결.

| 문제 | 원인 | 해결 | 결과 |
|---|---|---|---|
| 호출어 "자비스"를 자꾸 놓침 | 말소리 구간 자르기(VAD)가 **첫 음절 "자"를 잘라냄** — 파일 통째 평가에선 드러나지 않았다 | 구간 앞 0.3초 여유 + 숫자 정규화 | 명령까지 맞은 문장 **16 → 28 / 34** (Mac) |
| 데이터를 늘렸는데 더 나빠짐 | 같은 말투만 875문장 추가 → 틀린 실행 **11 → 33건** | 같은 수를 **새 말투**로 추가 | 79.3% → 83.5% → **86.9%** — 양보다 다양성 |
| LLM 1건이 들쭉날쭉 느림 | llama.cpp 입력 처리 스레드가 코어 10개 전부 사용 | 생성·입력 스레드 4로 고정 | 평균 287 → **204 ms**, 최대 2,485 → 296 ms (Mac) |
| 보드에서 다급한 "멈춰"를 못 들음 | 반복하면 호출어 첫 글자가 잘리고, 경고 음성 재생 중엔 입력을 무시 | 문장 중간 호출어 인정 · 명령 직후 12초 대화 모드 · 응답 중에도 긴급 정지 수신 | 새 녹음 **17 → 20 / 20**, 반응 **1.56 → 1.30 s** (보드) |
| LLM이 위험 상황에서도 "켜기"를 냄 | LLM은 말 그대로 해석 — 위험 상태 8문장 중 8개가 실행형 | 판단을 LLM에서 떼어 **결정론적 Guard**로 | Guard 후 통과 **0 / 8** (보드) |

> 평가 정직성: 고칠 때 참고한 녹음(14 → 18/20)과, 다 고친 뒤 처음 녹음한 평가용 녹음(20/20)을 분리했다. 개선 규칙은 val로 정하고 test는 보고만 했다.

<br>

## 🙋 내 역할 — 이현종 ([@Navi-Up](https://github.com/Navi-Up))

**음성 → 명령 AI 서비스와 보드 통합**을 맡았다. 저장소 커밋 427개 중 **349개**, 머지된 PR 85개 중 **74개**.

- 🎙️ **음성** — VAD · SenseVoice 받아쓰기 · 호출어 · 오인식 사전 · TTS 응답 ([audio_svc](services/audio_svc/README.md))
- 🧠 **LLM** — 데이터 파이프라인 · LoRA 학습 v1~v5 · GGUF 8비트 변환 · 규칙 파서 대체 · 평가 ([llm_svc](services/llm_svc/README.md) · [training](training/README.md))
- 🔌 **연결** — 가상 주방 게이트웨이 · 가짜 가상 주방 · 실시간 웹 시연 화면 ([kitchen_gw](services/kitchen_gw/README.md) · `services/webview`)
- 🧪 **측정 도구** — 지연 분해 · STT/LLM 평가 · 리허설 · 30분 구동 · 자원 측정 ([bench](bench/README.md))
- 📟 **보드** — Orange Pi 설치 · YOLO RKNN 변환 · 전 지표 보드 실측 ([recipes](recipes/))
- ⚙️ **개발 환경** — 원클릭 셋업 · 서비스 런처 · 컨벤션 훅 · CI ([scripts](scripts/))

<br>

## 🤝 일하는 방식

| | |
|---|---|
| **인터페이스 먼저** | 메시지 규격을 먼저 정하고, Unity 없이도 같은 규격에 답하는 **가짜 가상 주방**으로 각자 병렬 개발 |
| **이슈 → PR → 리뷰 → CI** | 모든 변경은 다른 팀원 승인 1명 + 형식 · 테스트 · 모델 파일 검사 통과 후 머지 — PR **85** · 이슈 **94** |
| **결정은 기록으로** | "RKLLM 대신 llama.cpp", "학습 대신 사전학습 사람 감지" 같은 결정 **21건**을 이유와 함께 ([결정 기록](docs/decisions/index.md)) |
| **실측만 기록** | 모든 값에 측정일 · 장치 · 데이터셋 · 커밋을 남기고, Mac 값은 참고값 · 보드 값이 기준 ([METRICS](docs/METRICS.md)) |
| **테스트** | 자동 테스트 **1,262개** |

<br>

## 🧰 기술 스택

| 영역 | 사용 |
|---|---|
| 하드웨어 | Orange Pi 5 Plus (RK3588, 16 GB, NPU 6 TOPS) · 핀마이크 · USB 사운드카드 |
| 음성 | Silero VAD · SenseVoice (sherpa-onnx, int8) · VITS 한국어 TTS |
| 언어 모델 | Qwen3-0.6B · LoRA (PEFT) · llama.cpp GGUF q8_0 |
| 비전 | YOLOv8n COCO · RKNN Toolkit Lite2 (INT8 NPU) |
| 통신 · 서비스 | Python · MQTT (Mosquitto) · 서비스별 프로세스 |
| 가상 주방 | Unity · MQTTnet |
| 품질 | pytest · ruff · pre-commit · GitHub Actions |

<br>

## 🚀 빠른 시작

```bash
git clone https://github.com/Navi-Up/Jarvis.git && cd Jarvis
python3 scripts/setup.py                                   # 가상환경 · 의존성 · git 훅 · 검사까지 한 번에

# 하드웨어 없이 써 보기
python -m services.llm_svc parse "3분 뒤에 2번 불 꺼"        # 문장 하나 → 명령
python -m services.simulator services/simulator/scenarios/overheat.yaml --speed 10

# 노트북 시연 구성 (보드 없이, 가짜 가상 주방) — MQTT 브로커 필요
python3 scripts/launch.py --config scripts/launch_demo.yaml
```

음성 모델(SenseVoice · Silero VAD · VITS)과 LLM 가중치는 git에 없다 → [모델 받기](services/audio_svc/README.md#모델-받기-한-번만) · 환경 상세는 [Local Development](docs/workflows/local-development.md).

<details>
<summary><b>📁 폴더 구조</b></summary>

```text
common/      메시지 봉투 · MQTT 버스 · 명령 스키마 (모든 서비스 공용)
services/    서비스 (프로세스 하나 = 폴더 하나)
kitchen/     가상 주방 Unity 프로젝트
bench/       측정 스크립트 (지연 · STT · LLM 평가 · 리허설 · 자원)
training/    학습 · 변환 (LLM 데이터 · LoRA · GGUF · YOLO RKNN)
data/        매니페스트 · 대본 · LLM 텍스트 데이터 (녹음 · 모델 파일은 git 제외)
docs/        계획 · 아키텍처 · 지표 · 결정 기록 · 규칙
recipes/     따라 하는 절차 (보드 세팅 · 변환 · 녹음)
scripts/     개발 도구 (setup · 런처 · 컨벤션 검사)
```

</details>

<br>

## 👥 팀

**2026-2 산학협력 프로젝트 · 모바일시스템응용프로젝트** — N분반 5팀 삼성 · 지도교수 정병덕 · 산업체 멘토 **마음AI**

| 이름 | 역할 |
|---|---|
| 신지호 | 팀장 · 발표 구성 · 일정 조율 |
| **이현종** | 음성 → 명령 AI · 보드 통합 · 측정 도구 |
| 최지환 | 상황 인식 State Machine · Safety Guard · 자동 차단 |
| 최석진 | Unity 가상 주방 · MQTT 연결 |

<sub>원본 저장소: [samsung-team-jarvis/jarvis](https://github.com/samsung-team-jarvis/jarvis) · 문서: [인덱스](docs/index.md) · [PLAN](docs/PLAN.md) · [아키텍처](docs/architecture/overview.md) · [인터페이스 규격](docs/architecture/interfaces.md)</sub>
