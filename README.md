<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=16324F&height=200&section=header&text=KSLens&fontSize=65&fontColor=ffffff" width="100%"/>

### 인간–AI 상호작용 기반 실시간 수어–음성 변환 소통 지원 시스템

Real-Time Korean Sign Language Recognition & Speech Conversion

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![WebSocket](https://img.shields.io/badge/WebSocket-16324F?style=flat-square)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)

</div>

[Features](#-key-features) · [Architecture](#-system-architecture) · [Pipeline](#-recognition-pipeline) · [WebSocket](#-websocket-specification) · [Model](#-ai-model) · [Results](#-model-performance) · [Contribution](#-team--contribution) · [Quick Start](#-quick-start)

<br>

## 📌 Project Overview

KSLens는 웹캠으로 입력된 한국 수어 동작을 실시간으로 인식하고,
인식된 단어를 자연스러운 한국어 문장과 음성으로 변환하는
AI 기반 웹 소통 지원 시스템입니다.

별도의 애플리케이션 설치 없이 PC 및 모바일 브라우저에서
사용할 수 있도록 구현하였습니다.

<p align="center">
  <img src="./readme_assets/main.png" width="90%"/>
</p>


| 항목 | 내용 |
| :--- | :--- |
| 개발 기간 | 2026.04.03 ~ 2026.10.13 |
| 개발 인원 | 3명 |
| 프로젝트 유형 | 캡스톤 디자인 |
| 담당 역할 | AI 모델 및 전체 시스템 핵심 개발 |
| 지원 환경 | PC / Mobile Web |

<br>

## 🛠️ Tech Stack

| Category | Technologies |
| :--- | :--- |
| Backend | Python, asyncio, websockets |
| Frontend | React 19, Vite 6, Tailwind CSS 4 |
| AI / Deep Learning | TensorFlow, Keras |
| Computer Vision | MediaPipe, OpenCV |
| Data Processing | NumPy |
| Generative AI | Gemini API |
| Network | Cloudflare Tunnel, HTTPS, WSS |
| Version Control | Git, GitHub |

<br>

## 💻 Key Features

### 01. Main Page

별도의 프로그램 설치 없이 웹 브라우저에서
실시간 수어 번역 서비스를 이용할 수 있습니다.

<p align="center">
  <img src="./readme_assets/main-page.png" width="90%"/>
</p>

<br>

---

### 02. Real-Time Sign Language Recognition

웹캠으로 수어 동작을 입력받아 손과 신체의 랜드마크를
추출하고, AI 모델을 통해 수어 단어와 예측 신뢰도를
실시간으로 제공합니다.
<!--
<details>
<summary><b>🎬 시연 영상 보기 (Click to expand)</b></summary>
-->
<p align="center">
  <img src="./readme_assets/sign-recognition.gif" width="75%"/>
</p>

</details>

<br>

---

### 03. Sentence Translation & Speech Output

인식된 수어 단어를 순차적으로 누적하고,
Gemini API를 활용하여 자연스러운 한국어 문장으로 변환합니다.

변환된 문장은 브라우저 TTS를 통해 음성으로 출력됩니다.

<!-- <details>
<summary><b>🎬 시연 영상 보기 (Click to expand)</b></summary>
-->
<p align="center">
  <img src="./readme_assets/sentence-translation.gif" width="75%"/>
</p>

</details>

<br>

---

### 04. Mobile Web Support

HTTPS 및 WSS 통신 환경을 구성하여
모바일 브라우저에서도 카메라를 활용한 수어 인식이 가능합니다.
<!--
<details>
<summary><b>🎬 시연 영상 보기 (Click to expand)</b></summary>
-->
<p align="center">
  <img src="./readme_assets/mobile-view.gif" width="30%"/>
</p>

</details>

<br>

## 🏗️ System Architecture

<p align="center">
  <img src="./readme_assets/software-architecture.png" width="85%"/>
</p>

- **Presentation Tier** : 실시간 영상 입력, 랜드마크 시각화, 번역 결과 및 음성 출력
- **Communication Layer** : WebSocket Proxy 및 모바일 HTTPS 접속 환경
- **Application Tier** : 영상 전처리, 랜드마크 추출, AI 추론 및 단어 누적
- **External API** : Gemini 기반 자연어 문장 생성

<br>

## 🔄 Recognition Pipeline

<p align="center">
  <img src="./readme_assets/recognition-pipeline.png" width="100%"/>
</p>

문장 변환은 사용자의 번역 요청 시 수행됩니다. Gemini API가 미설정되거나 호출에 실패하면 규칙 기반 변환으로 전환합니다.

<br>

## ⚙️ Core Implementation

| Category | Implementation | Source |
| :--- | :--- | :--- |
| Frame Transport | 640 × 360 JPEG(Base64), 33ms 전송 시도 간격, 이전 프레임 응답 대기 및 WebSocket 버퍼 제어 | [CameraViewport.jsx](./src/components/CameraViewport.jsx) |
| Landmark Extraction | OpenCV 디코딩·좌우 반전, MediaPipe Hand/Pose 동시 처리, 누락 랜드마크 0 채움 | [ksl_server.py](./server/ksl_server.py) |
| Sequence Processing | 양손 42개와 신체 33개 XYZ 좌표를 225차원으로 구성하고 30프레임 균등 샘플링 | [ksl_server.py](./server/ksl_server.py) |
| Inference | tf.function 기반 모델 호출, 서버 시작 시 Warm-up, 67개 클래스 확률 출력 | [ksl_server.py](./server/ksl_server.py), [bilstm_attention.py](./server/bilstm_attention.py) |
| Prediction Stabilization | 확률 평균, 연속 판정, 쿨다운 및 손 감지 상태 기반 중복 인식 제어 | [ksl_server.py](./server/ksl_server.py) |
| Sentence Generation | Gemini 문장 재구성, 실패 또는 미설정 시 규칙 기반 Fallback | [ksl_server.py](./server/ksl_server.py), [sentence.py](./server/sentence.py) |
| Speech Output | 브라우저 Speech Synthesis API 기반 한국어 음성 출력 | [TranslationPanel.jsx](./src/components/TranslationPanel.jsx) |
| WebSocket Proxy | /ws 경로를 로컬 Python 서버로 전달, 개발용 HTTPS/WSS 터널 연결 | [vite.config.ts](./vite.config.ts) |

### Recognition Parameters

| Parameter | Value |
| :--- | ---: |
| Model Input Frames | 30 |
| Minimum Frames | 12 |
| Confidence Threshold | 0.7 |
| Smoothing Window | 3 |
| Confirmation Streak | 3 |
| Cooldown | 0.4s |
| Time Window | 3s |
| Hand Timeout | 0.8s |

33ms는 프레임 전송 시도 간격이며 실제 FPS나 추론 지연을 보장하지 않습니다. 손이 사라지는 경우 별도의 최종 판정이 수행됩니다.

<br>

## 🔌 WebSocket Specification

브라우저는 현재 페이지의 호스트와 프로토콜에 따라 `ws://` 또는 `wss://`의 `/ws` 경로에 접속합니다. Vite 개발 서버가 로컬 Python WebSocket 서버(8765)로 전달합니다. 메시지는 JSON 형식입니다.

| Direction | Type | Main Fields / Behavior |
| :--- | :--- | :--- |
| Client → Server | frame | image (JPEG Base64) |
| Client → Server | translate | words (단어 배열, 생략 시 누적 단어 사용) |
| Client → Server | reset | 인식 버퍼 및 누적 문장 초기화 |
| Client → Server | pause | 문장은 유지하고 인식 버퍼 초기화 |
| Server → Client | prediction | label, englishLabel, confidence, sentence, added, handDetected, buffer, inferenceMs, processingMs |
| Server → Client | translated_sentence | text, originalWords, source, fallbackReason |
| Server → Client | translation_error | message |
| Server → Client | reset_ready | sentence |
| Server → Client | paused | sentence |

Source: [Python Server](./server/ksl_server.py) · [WebSocket Client](./src/pages/Realtime.jsx)

<br>

## 🧠 AI Model

Bi-LSTM과 Temporal Attention을 활용하여
연속적인 수어 동작의 시간적 특징을 학습하고 분류합니다.

<p align="center">
  <img src="./readme_assets/KLens_model_architecture.png" width="100%"/>
</p>

<br>


### Training Configuration

| Parameter | Value |
| :--- | :--- |
| Input Shape | 30 × 225 |
| Output Classes | 67 |
| Optimizer | Adam |
| Loss Function | Focal Loss |
| Dropout / Recurrent Dropout | 0.6 / 0.3 |
| Cross Validation | Stratified 5-Fold |
| Checkpoint Selection | Minimum Validation Loss |

학습 설정은 기존 모델 및 학습 기록을 기준으로 정리하였습니다.

<br>

## 📊 Model Performance

### Final Presentation Results

최종 프로젝트 발표에서 보고한 수어 단어 분류 성능입니다.

<p align="center">
  <img src="./readme_assets/model-performance.png" width="85%"/>
</p>

| Metric | Bi-LSTM | Bi-LSTM + Attention |
| :--- | ---: | ---: |
| Accuracy (발표 기준) | 80.76% | **88.73%** |
| Macro F1-score | 80.05% | **83.80%** |
| Top-3 Accuracy | 93.23% | **95.30%** |

88.73%는 기존 기록의 최고 정확도이며, Macro F1과 Top-3 Accuracy는 평균 성능입니다. 따라서 위 발표 결과를 동일 조건에서 산출한 평균 성능 비교로 해석하지 않습니다.

### Attention Ablation Study

2026.11.24 별도로 진행한 동일 데이터 분할 및 학습 조건의 비교 실험입니다.

| Metric | Bi-LSTM | Bi-LSTM + Attention |
| :--- | ---: | ---: |
| Mean Accuracy | 80.76% | **81.83%** |
| Mean Macro F1 | 80.05% | **81.13%** |
| Mean Weighted F1 | 80.64% | **81.51%** |
| Mean Top-3 Accuracy | 93.23% | **94.80%** |
| Parameters | 179,143 | 181,255 |

Attention 적용 시 평균 정확도가 1.07%p 향상되었으며, 파라미터 수는 약 1.18% 증가하였습니다. 평균 분류 성능은 향상되었으나 Fold 간 편차도 증가하였습니다.


<br>

## 🧪 Test & Validation

현재 저장소에서 확인 가능한 검증 장치는 모델 출력 차원과 클래스 목록 길이 비교, 입력 피처 차원 검사, 서버 시작 시 모델 Warm-up 및 프레임별 처리·추론 시간 기록입니다. 별도 자동화 테스트 실행 결과는 포함되어 있지 않습니다.

<br>

## 🤝 Team & Contribution

3인 캡스톤 공동 개발 프로젝트입니다. 아래는 개인 담당 개발 범위입니다.

| Category | Contribution | Source |
| :--- | :--- | :--- |
| AI | 데이터 수집·전처리, Bi-LSTM + Temporal Attention 모델 개발 | [Model Definition](./server/bilstm_attention.py) |
| Backend | Python WebSocket 서버, 실시간 추론 및 예측 안정화 | [Server](./server/ksl_server.py) |
| NLP | Gemini 연동 및 규칙 기반 문장 변환 | [Sentence](./server/sentence.py), [Server](./server/ksl_server.py) |
| Frontend | React 카메라·번역 UI, 서버 연동 및 음성 출력 | [Realtime](./src/pages/Realtime.jsx), [Components](./src/components) |
| Integration | Vite Proxy 및 Cloudflare Tunnel 개발용 모바일 접속 구성 | [Vite Config](./vite.config.ts) |

데이터 수집·학습 원본은 현재 저장소에 포함되어 있지 않습니다.

<br>

## 📂 Project Structure

```text
KSLens/
├── server/
│   ├── model/
│   │   ├── best_model.keras        # 학습된 수어 인식 모델
│   │   └── class_names_kfold.json  # 67개 수어 클래스
│   ├── ksl_server.py               # 실시간 WebSocket 서버 및 AI 추론
│   ├── bilstm_attention.py         # Bi-LSTM + Temporal Attention
│   ├── sentence.py                 # 규칙 기반 문장 변환 (Fallback)
│   ├── vocabulary.py               # 수어 라벨 및 한국어 단어 매핑
│   ├── hand_landmarker.task        # 손 랜드마크 추출 모델
│   └── pose_landmarker_lite.task   # 신체 랜드마크 추출 모델
│
├── src/
│   ├── components/
│   │   ├── CameraViewport.jsx      # 카메라 및 랜드마크 시각화
│   │   ├── TranslationPanel.jsx    # 번역 결과 및 음성 출력
│   │   ├── SettingsModal.jsx       # 사용자 설정
│   │   ├── StatsBar.jsx            # 실시간 추론 상태
│   │   └── Header.jsx              # 서버 연결 상태
│   ├── data/
│   │   └── signData.js             # 수어 프리셋 데이터
│   ├── pages/
│   │   ├── Home.jsx                # 메인 페이지
│   │   └── Realtime.jsx            # 실시간 수어 번역 페이지
│   ├── App.jsx                     # 앱 라우팅
│   └── main.jsx                    # React 진입점
│
├── readme_assets/                  # 프로젝트 소개 및 시연 자료
├── .env.example                    # 환경변수 설정 예시
├── .gitignore                      # Git 제외 규칙
├── requirements.txt                # Python 의존성
├── package.json                    # Node.js 의존성
├── vite.config.ts                  # Vite 및 WebSocket Proxy 설정
└── README.md
```

| Directory / File | Description |
| :--- | :--- |
| `server/` | 실시간 영상 데이터 처리 및 AI 추론·번역 서버 |
| `server/model/` | 학습된 수어 인식 모델 및 클래스 정보 |
| `src/` | React 기반 사용자 인터페이스 |
| `vite.config.ts` | 프론트엔드와 WebSocket 서버 간 프록시 설정 |
| `readme_assets/` | 시스템 아키텍처 및 기능 시연 자료 |

<br>

## 🏆 Achievements

### Award

- 제18회 캡스톤 디자인 경진대회 장려상 (3등)
- 건양대학교 · 2026.10.22

### Conference Presentation

**Human–AI Interaction-Based Real-Time Communication
Support System for Sign Language-to-Speech Conversion**

- 대한인간공학회(ESK) 2026 추계학술대회
- Conference Abstract · First Author · Presentation

<br>

## 🚀 Quick Start

<details>
<summary><b>프로젝트 설치 및 실행 방법</b></summary>

### Prerequisites

- Python 3.10 (requirements.txt 기준)
- Node.js 및 npm (Vite 6 호환 환경)
- 웹캠 및 브라우저 카메라 권한

### Clone & Install

```bash
git clone https://github.com/twobbbin/KSLens.git
cd KSLens
python -m pip install -r requirements.txt
npm ci
```

### Environment Variables

루트의 `.env.example`을 `server/.env`로 복사한 뒤 필요하면 Gemini API Key 및 사용할 모델명을 설정합니다. 키를 설정하지 않으면 규칙 기반 문장 변환으로 동작합니다.

### Backend

```bash
cd server
python ksl_server.py
```

WebSocket: ws://localhost:8765

### Frontend

별도 터미널에서 프로젝트 루트 기준으로 실행합니다.

```bash
npm run dev
```

Web: http://localhost:3000

### Mobile Web Test

```bash
cloudflared tunnel --url http://127.0.0.1:3000
```

Cloudflare Tunnel은 개발 및 모바일 테스트용입니다. 현재 인증 없는 테스트 서버이므로 민감한 영상이나 대화를 입력하지 말고 사용 후 터널을 종료하세요.

> 설치 절차는 현재 설정 파일을 기반으로 작성했으며 이번 README 정리에서 서버와 모델을 재실행한 것은 아닙니다.

</details>

<img src="https://capsule-render.vercel.app/api?type=waving&color=16324F&height=100&section=footer" width="100%"/>
