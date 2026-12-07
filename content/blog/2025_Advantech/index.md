---
title: 2025 Advantech AIoT Innoworks Project Second Prize 수상
date: "2025-12-18"
description: "HCI연구실 Vibration4팀이 진동 데이터 기반 설비 정비 시점 예측 시스템으로 2025 Advantech AIoT Innoworks Project에서 Second Prize를 수상했다."
featuredImage: ./image.png
---

#### 진동 데이터와 AIoT를 결합한 설비 예지보전 시스템 개발

인하대학교 HCI연구실의 홍택수·서동현 연구원과 학부 연구생 임서현·구민석 학생이 참여한 **Vibration4팀**이 「2025 Advantech AIoT Innoworks Project」에서 **Second Prize(Advantech KR Representative Award)**를 수상했다.

![2025 Advantech AIoT Innoworks Project Second Prize를 수상한 Vibration4팀](./image.jpg)

Vibration4팀은 **「진동 데이터 기반 설비 정비 시점 예측 시스템」**을 개발했다. 제조·플랜트 현장에서 발생하는 예기치 못한 설비 고장과 불필요한 정기 점검 문제에 주목해, 실시간 진동 데이터로 이상 징후를 조기에 탐지하고 임계치에 도달하기까지 남은 시간을 예측하여 정비 시점을 제시하는 것을 목표로 했다.

**센서 데이터 수집부터 모니터링까지 연결한 AIoT 시스템**

시스템은 어드밴텍 WISE-2410 센서와 WISE-6610 LoRaWAN 게이트웨이를 활용해 진동 데이터를 수집하고, MQTT 통신과 PostgreSQL 데이터베이스를 통해 데이터를 연계하는 구조로 구성했다. 또한 WISE-PaaS 대시보드에서 설비 상태와 분석 결과를 확인할 수 있도록 해, 데이터 수집·저장·분석·시각화로 이어지는 흐름을 구현했다.

**진동 신호의 특징을 학습하는 인공지능 모델**

AI 모델 개발에는 한국기계연구원(KIMM)의 베어링 열화 데이터셋을 활용했다. 서로 직교하는 두 센서의 진동 신호를 Cross-Magnitude STFT 방식으로 분석해 공통으로 나타나는 진동 성분을 파악하고, 변환한 이미지를 Vision Transformer(ViT) 인코더에 입력해 시점별 특징을 추출했다. 이를 통해 진동 변화에 기반한 설비 상태 예측을 연구했다.

이번 프로젝트는 연구원과 학부 연구생이 함께 산업용 IoT 장비와 인공지능 분석 기술을 결합해 설비 유지보수 문제에 접근한 성과다. Vibration4팀은 설비 상태에 따른 정비 의사결정을 지원하는 예지보전 시스템을 선보이며 AIoT 기술의 산업 현장 활용 가능성을 제시했다.

[관련 보도: 어드밴텍, 인하대와 '이노웍스' 성료](https://www.etnews.com/20251230000165)
