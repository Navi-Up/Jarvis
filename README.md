<div align="center">

# JARVIS

온디바이스 음성 스마트 주방 어시스턴트

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Orange Pi 5 Plus](https://img.shields.io/badge/Orange_Pi_5_Plus-RK3588-FF6F00?style=flat-square)
![llama.cpp](https://img.shields.io/badge/llama.cpp-GGUF-000000?style=flat-square)
![Qwen3](https://img.shields.io/badge/Qwen3--0.6B-LoRA-6E40C9?style=flat-square)
![YOLOv8](https://img.shields.io/badge/YOLOv8n-RKNN-00A3E0?style=flat-square)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=eclipsemosquitto&logoColor=white)
![Unity](https://img.shields.io/badge/Unity-000000?style=flat-square&logo=unity&logoColor=white)

<img src="docs/assets/readme/web_demo.png" width="90%" alt="웹 시연 화면">

</div>

혼자 가게를 보는 사장님을 위한 음성 주방 어시스턴트입니다.
"자비스, 1번 화구 약하게"처럼 말로 장치를 조작하고, 불을 켜 둔 채 자리를 비우거나 온도가 너무 오르면 경고한 뒤 알아서 끕니다.
음성 인식, LLM, 사람 감지를 모두 Orange Pi 5 Plus 한 대에서 돌리고 인터넷은 쓰지 않습니다.

- 2026-2 산학협력 프로젝트 (모바일시스템응용프로젝트), 산업체 멘토 마음AI
- 4인 팀, 저(이현종)는 음성 → 명령 파트와 보드 통합 담당
- 기간: 2026.10 ~ 2026.11

<br>

## Results

보드(Orange Pi 5 Plus)에서 2026-11-17에 측정한 값입니다. 측정 조건과 커밋은 [METRICS](docs/METRICS.md)에 남겨 두었습니다.

| 명령 해석 정확도 | 실제 마이크 명령 | 말 끝 → 장치 동작 | 30분 연속 구동 | 위험 명령 통과 | 사람 감지 |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **91.6%** | **20/20** | **1.3s** | **75/75** | **0/8** | **18ms** |
| test 474문장 | 새로 녹음한 문장 | 서비스 8개 동시 | 제어 실패 0 | Guard 적용 후 | NPU (CPU 210ms) |

<table>
<tr>
<td width="58%"><img src="docs/assets/readme/unity_kitchen.png" alt="Unity 가상 주방"></td>
<td width="42%"><img src="docs/assets/readme/board_setup.jpg" alt="보드 실측 환경"></td>
</tr>
<tr>
<td align="center"><sub>Unity 가상 주방. 보드 명령을 받아 장치를 움직이고 온도와 상태를 돌려줍니다</sub></td>
<td align="center"><sub>보드 실측 환경 (Orange Pi 5 Plus, 핀마이크, 스피커)</sub></td>
</tr>
</table>

실제 가스레인지나 220V 장치는 다루기 어려워서, Unity로 만든 가상 주방을 보드에 MQTT로 연결해 시연했습니다. ([결정 기록](docs/decisions/2026-10-05-virtual-kitchen-demo.md))

<br>

## Architecture

서비스마다 프로세스를 따로 띄우고, 로컬 MQTT로만 메시지를 주고받습니다. 메시지 형식은 [interfaces.md](docs/architecture/interfaces.md)에 정리했습니다.

```mermaid
flowchart LR
    MIC[마이크] --> AUDIO[audio_svc<br/>VAD · STT · 호출어]
    AUDIO -- stt/text --> LLM[llm_svc<br/>Qwen3-0.6B LoRA]
    LLM -- llm/function_call --> GUARD{{safety_guard}}
    AUDIO -. 긴급 정지 .-> GUARD

    KITCHEN[Unity 가상 주방] -- 화면 --> VISION[vision_svc<br/>YOLOv8n · NPU]
    KITCHEN -- 온도 · 장치 상태 --> GW[kitchen_gw]
    VISION --> FUSION[fusion_svc<br/>State Machine]
    GW --> FUSION
    FUSION -- fusion/state --> GUARD

    GUARD -- control/command --> GW
    GW --> KITCHEN
    GUARD -- guard/decision --> TTS[음성 응답]

    classDef safe fill:#dcf5ea,stroke:#0f9d6b,color:#0f1b2d
    classDef ai fill:#dbe7ff,stroke:#2563eb,color:#0f1b2d
    class GUARD,FUSION safe
    class LLM,AUDIO,VISION ai
```

LLM은 문장을 명령으로 바꾸는 역할만 하고, 실행 여부는 규칙 기반 Safety Guard가 판단합니다. 작은 모델은 틀릴 수 있어서 안전 판단은 맡기지 않았습니다.

| 계층 | 위치 | 동작 |
|---|---|---|
| Safety Guard | 보드 | 현재 상태에서 위험한 명령은 거절. 결제는 10초 안에 "네"라고 답해야 실행 |
| 자동 차단 | 보드 | 240°C 이상이면 해당 장치 OFF, 사람 없이 60초가 지나면 가열 장치 OFF |
| 자체 차단 | 가상 주방 | 보드 신호가 3초 끊기거나 265°C가 되면 스스로 OFF (보드가 멈춰도 동작) |

"멈춰", "불 났어"는 LLM을 거치지 않고 바로 긴급 정지로 처리합니다.

<br>

## Tech

<details open>
<summary><b>함수 토큰 출력 (마음AI SUDA 방식)</b></summary>
<br>

LLM이 JSON을 직접 생성하는 대신 짧은 함수 토큰을 내고, 보드에서 검증한 뒤 JSON 명령으로 바꿉니다. 출력 토큰이 적어 빠르고, 끝 토큰이 있어서 생성이 확실하게 끝납니다.

```text
"자비스, 후드 세게 해 줘"
→ <jarvis_3>(target=hood, level=3)<jarvis_end>
→ {"action": "SET_LEVEL", "target": "hood", "level": 3}
```

함수 14개, 장치 8종을 스키마로 검사하고, 형식이 틀리면 규칙 파서 결과로 대신합니다.

</details>

<details open>
<summary><b>작은 모델을 직접 학습</b></summary>
<br>

| 방법 | 정확도 (test 474) | 비고 |
|---|:---:|---|
| Qwen3.5-2B, 프롬프트만 | 44.5% | Mac |
| 규칙 파서 (기준선) | 82.5% | |
| Qwen3-0.6B LoRA v4 | 86.9% | Mac |
| 보드 GGUF q8_0 + 규칙 파서 대체 | **91.6%** | 보드, 1건 666ms |

명령 데이터를 직접 만들어(train 2,198 / val 508 / test 474) 학습했고, 8비트로 줄여도(1.2GB → 639MB) 정확도는 같았습니다.

</details>

<details open>
<summary><b>보드 자원 배치</b></summary>
<br>

| 작업 | 실행 위치 | 보드 측정 |
|---|---|---|
| 사람 감지 (YOLOv8n INT8) | NPU | 18ms, CPU 모델과 판단 25/25 일치 |
| 명령 해석 (LLM) | CPU 4스레드 | 1건 666ms |
| 받아쓰기 (SenseVoice) | CPU | CER 10.6%, RTF 0.047 |
| 서비스 8개 30분 구동 | | 메모리 최대 2.3GB / 16GB, 팬 없이 최고 73°C |

</details>

<br>

## Troubleshooting

| 문제 | 원인 | 해결 | 결과 |
|---|---|---|---|
| 호출어 "자비스"를 자주 놓침 | VAD가 말소리 구간을 자르면서 첫 음절 "자"를 잘라냄 | 구간 앞 0.3초 여유, 숫자 표현 정규화 | 명령까지 맞은 문장 16 → 28 / 34 (Mac) |
| 데이터를 늘렸는데 결과가 나빠짐 | 기존과 같은 말투만 875문장 추가해서 틀린 실행이 11 → 33건 | 같은 양을 새로운 말투로 추가 | 79.3% → 83.5% → 86.9% |
| LLM 응답 시간이 들쭉날쭉 | llama.cpp가 입력 처리에 코어 10개를 다 사용 | 스레드 4개로 고정 | 평균 287 → 204ms, 최대 2,485 → 296ms (Mac) |
| 보드에서 급한 "멈춰"를 못 알아들음 | 반복하면 첫 글자가 잘리고, 경고 음성 재생 중엔 입력을 받지 않음 | 문장 중간 호출어 인정, 명령 직후 12초 대화 모드, 응답 중 긴급 정지 수신 | 새 녹음 17 → 20 / 20, 반응 1.56 → 1.30초 (보드) |
| 위험 상황에서도 LLM이 "켜기"를 냄 | LLM은 문장을 그대로 해석함 | 판단을 규칙 기반 Guard로 분리 | Guard 적용 후 통과 0 / 8 (보드) |

고칠 때 참고한 녹음과 평가용 녹음은 나눠서 측정했고, 규칙 보정은 val 데이터로만 정했습니다.

<br>

## My Role

이현종 ([@Navi-Up](https://github.com/Navi-Up)) · 음성 → 명령 파트, 보드 통합 · 커밋 427개 중 349개, 머지된 PR 85개 중 74개

| 영역 | 한 일 |
|---|---|
| 음성 | VAD, SenseVoice 받아쓰기, 호출어, 오인식 보정, TTS ([audio_svc](services/audio_svc/README.md)) |
| LLM | 명령 데이터 생성, LoRA 학습 v1~v5, GGUF 변환, 규칙 파서 대체, 평가 ([llm_svc](services/llm_svc/README.md), [training](training/README.md)) |
| 연결 | 가상 주방 게이트웨이, 가짜 가상 주방, 시연용 웹 화면 ([kitchen_gw](services/kitchen_gw/README.md), `services/webview`) |
| 측정 | 지연 측정, STT·LLM 평가, 리허설, 30분 구동, 자원 측정 ([bench](bench/README.md)) |
| 보드 | Orange Pi 설치, YOLO RKNN 변환, 보드 실측 ([recipes](recipes/)) |
| 개발 환경 | 셋업 스크립트, 서비스 런처, 커밋 규칙 검사 훅, CI ([scripts](scripts/)) |

<br>

## How We Worked

| | |
|---|---|
| 인터페이스 먼저 | 메시지 형식을 먼저 정하고, Unity 없이도 같은 형식으로 답하는 가짜 가상 주방으로 각자 개발 |
| PR 기반 협업 | 이슈 → 브랜치 → PR → 팀원 승인 → CI 통과 후 머지 (PR 85개, 이슈 94개) |
| 결정 기록 | 기술 선택의 이유를 문서로 남김 ([결정 기록](docs/decisions/index.md) 21건) |
| 실측 기록 | 측정값마다 날짜, 장비, 데이터셋, 커밋을 함께 기록. Mac 값은 참고, 보드 값이 기준 ([METRICS](docs/METRICS.md)) |
| 테스트 | 자동 테스트 1,262개 |

<br>

## Tech Stack

| 분야 | 사용 |
|---|---|
| Hardware | Orange Pi 5 Plus (RK3588, 16GB) |
| Speech | Silero VAD, SenseVoice (sherpa-onnx), VITS 한국어 TTS |
| LLM | Qwen3-0.6B, LoRA (PEFT), llama.cpp |
| Vision | YOLOv8n, RKNN Toolkit Lite2 |
| Backend | Python, MQTT (Mosquitto) |
| Simulation | Unity |
| Tooling | pytest, ruff, pre-commit, GitHub Actions |

<br>

## Getting Started

```bash
git clone https://github.com/Navi-Up/Jarvis.git && cd Jarvis
python3 scripts/setup.py

# 하드웨어 없이
python -m services.llm_svc parse "3분 뒤에 2번 불 꺼"
python -m services.simulator services/simulator/scenarios/overheat.yaml --speed 10

# 노트북에서 전체 구성 실행 (MQTT 브로커 필요)
python3 scripts/launch.py --config scripts/launch_demo.yaml
```

음성 모델과 LLM 가중치는 저장소에 포함하지 않았습니다. [모델 받기](services/audio_svc/README.md#모델-받기-한-번만), [Local Development](docs/workflows/local-development.md) 참고.

<details>
<summary><b>폴더 구조</b></summary>

```text
common/    메시지 형식, MQTT 버스, 명령 스키마
services/  서비스 (프로세스 하나에 폴더 하나)
kitchen/   Unity 가상 주방
bench/     측정 스크립트
training/  LLM 데이터, LoRA, GGUF·RKNN 변환
docs/      계획, 아키텍처, 측정 기록, 결정 기록
recipes/   보드 세팅, 변환, 녹음 절차
scripts/   셋업, 런처, 규칙 검사
```

</details>

<br>

## Team

N분반 5팀 삼성 · 지도교수 정병덕 · 산업체 멘토 마음AI

| 이름 | 담당 |
|---|---|
| 신지호 | 팀장, 발표, 일정 관리 |
| 이현종 | 음성 → 명령, 보드 통합, 측정 |
| 최지환 | 상황 인식, Safety Guard, 자동 차단 |
| 최석진 | Unity 가상 주방 |

원본 저장소: [samsung-team-jarvis/jarvis](https://github.com/samsung-team-jarvis/jarvis)
