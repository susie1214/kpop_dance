# 🎵 Mediapipe KPOP Dance Project

> **AI + Computer Vision 기반 KPOP Dance Recognition & Visualization**

## 📌 프로젝트 개요
이 프로젝트는 **Google Mediapipe**와 **OpenCV**를 활용하여  
실시간으로 **KPOP 댄스 동작을 인식하고 시각화**하는 데 목적이 있습니다.  

- **댄스 영상 분석 (`dance_clip.webm`)**
- **포즈 추출 및 시각화 (`test_cam_pose.ipynb`)**
- **실시간 비교 및 학습 (`side_by_side_live_v2.ipynb`)**
- **스테이지 & 캐릭터 리소스 (`kpop_dance.png`, `kpop_stage.jpg`)**

## 🛠 기술 스택
- **Language**: Python 3.11  
- **Framework**: Mediapipe, OpenCV, NumPy  
- **Visualization**: Matplotlib, Jupyter Notebook  
- **Environment**: venv (`.venv311/`)  

## 📂 프로젝트 구조
---
```
mediapiple/
├── dance_clip.webm # 샘플 댄스 영상
├── kpop_dance.png # 댄스 캐릭터 이미지
├── kpop_stage.jpg # 무대 배경 이미지
├── portfolio_김남호교님.pptx # 프로젝트 포트폴리오 자료
├── side_by_side_live_v2.ipynb # 실시간 비교 Notebook
├── test_cam_pose.ipynb # 카메라 포즈 추출 Notebook
└── .venv311/ # Python 가상환경
```
---
📊 주요 기능

Mediapipe 기반 포즈 인식

OpenCV 활용 영상 전처리

KPOP 댄스 동작의 실시간 비교/분석

