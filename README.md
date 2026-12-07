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

## 📌 Project Overview

KSLens는 웹캠으로 입력된 한국 수어 동작을 실시간으로 인식하고,
인식된 단어를 자연스러운 한국어 문장과 음성으로 변환하는
AI 기반 웹 소통 지원 시스템입니다.

별도의 애플리케이션 설치 없이 PC 및 모바일 브라우저에서
사용할 수 있도록 구현하였습니다.

| 항목 | 내용 |
| :--- | :--- |
| 개발 기간 | 2026.04.03 ~ 2026.10.13 |
| 개발 인원 | 3명 |
| 프로젝트 유형 | 캡스톤 디자인 |
| 담당 역할 | AI 모델 및 전체 시스템 핵심 개발 |
| 지원 환경 | PC / Mobile Web |

<br>

## 👩‍💻 My Role

- 수어 데이터 수집 및 전처리
- Bi-LSTM + Temporal Attention 기반 AI 모델 개발
- Python 기반 실시간 WebSocket 서버 구현
- 실시간 수어 추론 및 예측 안정화 로직 구현
- Gemini API 기반 자연어 문장 변환 기능 구현
- React 기반 웹 인터페이스 및 AI 서버 연동
- 브라우저 TTS 음성 출력 기능 구현
- Cloudflare Tunnel 기반 모바일 접속 환경 구성

<br>

## 🛠️ Tech Stack

| Category | Technologies |
| :--- | :--- |
| Backend | Python, asyncio, WebSocket |
| Frontend | React, Vite, Tailwind CSS |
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

### 02. Real-Time Sign Language Recognition

웹캠으로 수어 동작을 입력받아 손과 신체의 랜드마크를
추출하고, AI 모델을 통해 수어 단어와 예측 신뢰도를
실시간으로 제공합니다.

<p align="center">
  <img src="./readme_assets/sign-recognition.gif" width="65%"/>
</p>

<br>

### 03. Sentence Translation & Speech Output

인식된 수어 단어를 순차적으로 누적하고,
Gemini API를 활용하여 자연스러운 한국어 문장으로 변환합니다.

변환된 문장은 브라우저 TTS를 통해 음성으로 출력됩니다.

<p align="center">
  <img src="./readme_assets/sentence-translation.gif" width="65%"/>
</p>

<br>

### 04. Mobile Web Support

HTTPS 및 WSS 통신 환경을 구성하여
모바일 브라우저에서도 카메라를 활용한 수어 인식이 가능합니다.

<p align="center">
  <img src="./readme_assets/mobile-view.png" width="30%"/>
</p>

<br>

## 🏗️ System Architecture

<p align="center">
  <img src="./readme_assets/software-architecture.png" width="100%"/>
</p>

- **Presentation Tier** : 실시간 영상 입력, 랜드마크 시각화, 번역 결과 및 음성 출력
- **Communication Layer** : WebSocket Proxy 및 모바일 HTTPS 접속 환경
- **Application Tier** : 영상 전처리, 랜드마크 추출, AI 추론 및 단어 누적
- **External API** : Gemini 기반 자연어 문장 생성

<br>

## 🧠 AI Model

Bi-LSTM과 Temporal Attention을 활용하여
연속적인 수어 동작의 시간적 특징을 학습하고 분류합니다.

```mermaid
flowchart TD
    A["Hand & Pose Landmarks"]
    B["Input Sequence (30 × 225)"]
    C["Bidirectional LSTM"]
    D["Temporal Attention"]
    E["Classification"]
    F["67 Sign Language Classes"]

    A --> B --> C --> D --> E --> F

    classDef model fill:#16324F,stroke:#16324F,color:#FFFFFF
    class C,D model
```

| Component | Description |
| :--- | :--- |
| Input | 30 Frames × 225 Features |
| Bi-LSTM | 양방향 시계열 특징 학습 |
| Temporal Attention | 주요 시점의 특징에 가중치 부여 |
| Output | 67개 한국 수어 클래스 분류 |

<br>

## 📊 Model Performance

5-Fold Cross Validation을 통해 모델 성능을 평가하였습니다.

| Metric | Result |
| :--- | ---: |
| Number of Classes | 67 |
| Dataset Samples | 1,207 |
| Mean Accuracy | **84.27%** |
| Mean Macro F1-score | **0.8377** |
| Mean Top-3 Accuracy | **95.30%** |
| Best Fold Accuracy | **88.73%** |

> 위 성능은 모델 검증 데이터에 대한 평가 결과이며,
> 실제 서비스 환경에서의 실시간 인식 정확도와는 구분됩니다.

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

## 🚀 Getting Started

### Frontend

```bash
npm install
npm run dev -- --host 0.0.0.0
```

### Backend

필요한 Python 패키지와 학습 모델 파일을 준비한 후
WebSocket 서버를 실행합니다.

```bash
cd server
python ksl_server.py
```

### Mobile Web Test

```bash
cloudflared tunnel --url http://127.0.0.1:3000
```

> Cloudflare Tunnel은 개발 및 모바일 접속 테스트 환경에 활용하였습니다.

<img src="https://capsule-render.vercel.app/api?type=waving&color=16324F&height=100&section=footer" width="100%"/>
