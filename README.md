# JARVIS

혼자 가게를 보는 사장님을 위한 음성 주방 어시스턴트입니다.
"자비스, 1번 화구 약하게"처럼 말로 장치를 조작하고, 불을 켜 둔 채 자리를 비우거나 온도가 너무 오르면 경고한 뒤 알아서 끕니다.
음성 인식, LLM, 사람 감지를 모두 Orange Pi 5 Plus 한 대에서 돌리고 인터넷은 쓰지 않습니다.

2026-2 산학협력 프로젝트(모바일시스템응용프로젝트) 결과물이고, 산업체 멘토는 마음AI입니다.
4명이 만들었고 저(이현종)는 음성 → 명령 부분과 보드 통합을 맡았습니다.

![웹 시연 화면](docs/assets/readme/web_demo.png)

보드가 들은 말, LLM 출력, Safety Guard 판정, 응답 시간을 보여 주는 시연 화면입니다.

## 결과

보드(Orange Pi 5 Plus, RK3588)에서 2026-11-17에 잰 값입니다. 측정 조건과 커밋은 [METRICS](docs/METRICS.md)에 있습니다.

| 항목 | 값 | 조건 |
|---|---|---|
| 명령 해석 정확도 | 91.6% | test 474문장, 목표 90% |
| 실제 마이크로 말한 명령 | 20/20 | 수정 후 새로 녹음한 20문장 |
| 말 끝 → 장치 동작 | 1.3초 | 서비스 8개 동시 실행, 중앙값 |
| 30분 연속 구동 | 제어 75/75 | 서비스 종료 0 |
| 위험 상태에서 켜기 명령 통과 | 0/8 | Safety Guard 적용 후 |
| 사람 감지 (YOLOv8n) | 18 ms | NPU INT8, 같은 보드 CPU는 210 ms |

| Unity 가상 주방 | 보드 |
|---|---|
| ![Unity 가상 주방](docs/assets/readme/unity_kitchen.png) | ![보드 실측 환경](docs/assets/readme/board_setup.jpg) |

실제 가스레인지나 220V 장치는 학생 프로젝트에서 다루기 어려워서, Unity로 만든 가상 주방을 보드에 MQTT로 붙여 시연했습니다 ([결정 기록](docs/decisions/2026-10-05-virtual-kitchen-demo.md)).

## 구조

서비스마다 프로세스를 따로 띄우고, 서로 로컬 MQTT로만 메시지를 주고받습니다. 메시지 형식은 [interfaces.md](docs/architecture/interfaces.md)에 정해 두었습니다.

```mermaid
flowchart LR
    MIC[마이크] --> AUDIO[audio_svc<br/>VAD, STT, 호출어]
    AUDIO -- stt/text --> LLM[llm_svc<br/>Qwen3-0.6B LoRA]
    LLM -- llm/function_call --> GUARD[safety_guard]
    KITCHEN[Unity 가상 주방] -- 화면 --> VISION[vision_svc<br/>YOLOv8n NPU]
    KITCHEN -- 온도, 장치 상태 --> GW[kitchen_gw]
    VISION --> FUSION[fusion_svc<br/>State Machine]
    GW --> FUSION
    FUSION -- fusion/state --> GUARD
    GUARD -- control/command --> GW
    GW --> KITCHEN
    GUARD -- guard/decision --> TTS[음성 응답]
```

LLM은 문장을 명령으로 바꾸기만 하고, 실행할지는 규칙으로 된 Safety Guard가 정합니다.
작은 모델은 틀릴 수 있어서 안전 판단을 맡기지 않았습니다 ([결정 기록](docs/decisions/2026-10-02-llm-literal-guard-decides.md)).

안전장치는 세 겹입니다.

- Safety Guard: 지금 상태에서 위험한 명령은 거절합니다. 결제는 "결제할까요?"에 10초 안에 "네"라고 해야 실행됩니다.
- 자동 차단: 240°C를 넘으면 그 장치만 끄고, 사람 없이 60초가 지나면 가열 장치를 끕니다.
- 가상 주방 자체 차단: 보드 신호가 3초 끊기거나 265°C가 되면 가상 주방이 스스로 끕니다. 보드가 멈춰도 동작합니다.

"멈춰", "불 났어"는 LLM을 기다리지 않고 바로 긴급 정지로 갑니다.

## 명령 해석

LLM 출력은 마음AI SUDA에서 쓰는 함수 토큰 방식을 따랐습니다. JSON을 직접 생성하는 것보다 토큰이 적고, 끝 토큰이 있어서 생성이 확실히 끝납니다.

```text
"자비스, 후드 세게 해 줘"
→ <jarvis_3>(target=hood, level=3)<jarvis_end>
→ {"action": "SET_LEVEL", "target": "hood", "level": 3}
```

처음에는 큰 모델에 프롬프트만 주는 방법을 시험했는데 Qwen3.5-2B가 44.5%였습니다.
명령 데이터를 직접 만들어(train 2,198 / val 508 / test 474) Qwen3-0.6B를 LoRA로 학습하니 86.9%가 나왔고, 8비트(GGUF q8_0, 639 MB)로 줄여도 정확도는 그대로였습니다.
LLM 출력이 형식 검사에 걸리면 규칙 파서 결과로 대신하게 해서 보드에서 최종 91.6%입니다.

## 해결한 문제들

**호출어를 자주 놓쳤던 문제**
녹음 파일을 통째로 넣으면 잘 됐는데, 서비스에서는 "자비스"를 자주 놓쳤습니다.
VAD가 말소리 구간을 자를 때 첫 음절 "자"를 잘라내고 있었습니다. 구간 앞에 0.3초 여유를 두고 숫자 표현을 정규화해서, 명령까지 맞은 문장이 34개 중 16개에서 28개로 늘었습니다(Mac 측정).

**데이터를 늘렸더니 오히려 나빠진 문제**
기존 문장과 같은 말투로 875문장을 더 넣었더니, 엉뚱한 장치를 실행한 경우가 11건에서 33건으로 늘었습니다.
같은 수를 새로운 말투로 넣었을 때는 정확도가 올랐고, 이 방향으로 계속 보강해 86.9%까지 갔습니다.

**LLM 응답 시간이 들쭉날쭉했던 문제**
llama.cpp가 입력 처리에 코어를 전부 쓰면서 가끔 2초 넘게 걸렸습니다. 스레드를 4개로 고정하니 평균 287 ms에서 204 ms로, 최대 2,485 ms에서 296 ms로 줄었습니다(Mac 측정).

**보드에서 직접 써 보니 "멈춰"를 못 알아들은 문제**
급하게 "자비스 멈춰"를 반복하면 첫 글자가 잘렸고, 경고 음성이 나오는 동안에는 입력을 아예 받지 않았습니다.
문장 중간의 호출어도 받게 하고, 명령 직후 12초는 호출어 없이 말할 수 있게 하고, 응답 중에도 긴급 정지는 받도록 바꿨습니다.
고친 뒤 새로 녹음한 20문장이 17개에서 20개 모두 맞았고, 반응 시간은 1.56초에서 1.30초가 됐습니다.
고칠 때 참고한 녹음과 평가용 녹음은 따로 나눴습니다.

## 맡은 일

- `services/audio_svc`: VAD, SenseVoice 받아쓰기, 호출어, 오인식 보정, TTS
- `services/llm_svc`, `training/llm`: 명령 데이터 생성, LoRA 학습(v1~v5), GGUF 변환, 규칙 파서 대체, 평가
- `services/kitchen_gw`, `services/webview`: 가상 주방 연결, 가짜 가상 주방, 시연용 웹 화면
- `bench`: 지연 측정, STT·LLM 평가, 리허설, 30분 구동, 자원 측정
- 보드 설치, YOLO RKNN 변환, 보드 실측 전체
- `scripts`: 개발 환경 셋업, 서비스 런처, 커밋 규칙 검사 훅, CI

커밋 427개 중 349개, 머지된 PR 85개 중 74개를 작성했습니다.

## 팀 작업 방식

- 모듈 간 메시지 형식을 먼저 정하고, Unity가 없어도 같은 형식으로 답하는 가짜 가상 주방을 만들어 각자 따로 개발했습니다.
- 모든 변경은 이슈 → 브랜치 → PR → 다른 팀원 승인 → CI 통과 순서로 머지했습니다. PR 85개, 이슈 94개.
- 중요한 결정은 이유와 함께 [결정 기록](docs/decisions/index.md)으로 남겼습니다(21건).
- 측정값은 실제로 잰 것만 날짜, 장비, 커밋과 함께 적었습니다. Mac 값은 참고용이고 보드 값을 기준으로 삼았습니다.
- 테스트 1,262개.

## 사용 기술

- 보드: Orange Pi 5 Plus (RK3588, 16 GB)
- 음성: Silero VAD, SenseVoice (sherpa-onnx), VITS 한국어 TTS
- LLM: Qwen3-0.6B, LoRA (PEFT), llama.cpp
- 비전: YOLOv8n, RKNN Toolkit Lite2
- 서비스: Python, MQTT (Mosquitto)
- 가상 주방: Unity
- 기타: pytest, ruff, pre-commit, GitHub Actions

## 실행

```bash
git clone https://github.com/Navi-Up/Jarvis.git && cd Jarvis
python3 scripts/setup.py

# 하드웨어 없이
python -m services.llm_svc parse "3분 뒤에 2번 불 꺼"
python -m services.simulator services/simulator/scenarios/overheat.yaml --speed 10

# 노트북에서 전체 구성 (MQTT 브로커 필요)
python3 scripts/launch.py --config scripts/launch_demo.yaml
```

음성 모델과 LLM 가중치는 저장소에 없습니다. [모델 받기](services/audio_svc/README.md#모델-받기-한-번만), [Local Development](docs/workflows/local-development.md)를 참고해 주세요.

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

## 팀

N분반 5팀 삼성 · 지도교수 정병덕 · 산업체 멘토 마음AI

- 신지호: 팀장, 발표, 일정
- 이현종: 음성 → 명령, 보드 통합, 측정
- 최지환: 상황 인식, Safety Guard, 자동 차단
- 최석진: Unity 가상 주방

원본 저장소는 [samsung-team-jarvis/jarvis](https://github.com/samsung-team-jarvis/jarvis)입니다.
