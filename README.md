# Devterview (Developer + Interview)

Devterview는 개발 직군 면접 준비자를 위해 **질문 생성 → 실시간 답변 분석 → 피드백 리포트**를 제공하는 AI 면접 시뮬레이션 플랫폼입니다.

단순 채점이 아닌, 직무·면접 모드·자소서 맥락을 반영해 실전형 질문과 실행 가능한 개선 피드백을 제공합니다.

## 🌟 주요 기능

크게 4가지 Feature로 구성했습니다.

### 1. 면접 시뮬레이션 (Interview Simulation)

- AI 면접관과 실제 면접처럼 질의응답을 진행하는 기능입니다.
- 웹캠/마이크 기반으로 실전감 있는 연습 환경을 제공합니다.

### 2. 질문 생성 (Question Generation)

- 직무·면접 모드(인성/기술)·자기소개서를 반영해 맞춤형 질문을 검색·생성합니다.
- 지원자 맥락 기반 질문으로 실전 대비 효율을 높입니다.

### 3. 답변 분석 (Answer Analysis)

- 문항별 답변을 텍스트·음성 관점에서 분석합니다.
- 논리성, 핵심 키워드, 유창성, 말하기 속도 등을 종합 평가합니다.

### 4. AI 피드백 리포트 (AI Feedback Report)

- 강점, 보완점, 개선 방안을 포함한 리포트를 제공합니다.
- 면접 기록을 누적해 성장 추이를 확인할 수 있습니다.

## 🤖 AI & Data Pipeline

- 질문 생성 단계에서는 직무 정보와 면접 유형, 자기소개서 컨텍스트를 기반으로 **LLM 프롬프트**를 구성하고, **RAG 검색** 결과를 결합해 질문 품질과 직무 연관성을 높입니다.

- 답변 분석 단계에서는 **Whisper STT**로 발화 내용을 텍스트화한 뒤, 텍스트 평가 지표와 음성 지표를 산출합니다.

- 이후 문항별 결과를 통합해 사용자별 **약점 패턴**과 **개선 방안**을 도출하고, 면접 전체 **종합 리포트**로 반환합니다.

### Pipeline

<img src=".img/8.png" alt="AI 흐름" width="1000"/>

### Prompt

<img src=".img/10.png" alt="AI 흐름" width="1000"/>

### Evaluation

<img src=".img/9.png" alt="AI 흐름" width="1000"/>

### Model & Data

<img src=".img/11.png" alt="AI 흐름" width="1000"/>

## 📌 프로젝트 아키텍처

- 개발 안정성과 운영 리스크 최소화를 위해 개발 환경과 배포 환경을 분리했습니다.
- 빠르게 개발되는 기능들을 배포되는 서버와 유사한 환경에서 테스트 할 수 있도록 구성했습니다.

<img src=".img/architecture.png" alt="프로젝트 아키텍처" width="1000"/>

## 📌 CI/CD Pipeline

- 풀스택·클라우드·인공지능 팀의 지속적인 코드 통합과 배포를 위해 Jenkins 기반 CI/CD 파이프라인을 구축했습니다.
- Jenkins Controller/Agent 아키텍처를 적용해 빌드 에이전트를 유연하게 운영하고, 비용과 운영 효율을 함께 관리했습니다.

![CI/CD Pipeline](.img/cicd.png)

## 📌 프로젝트 프로세스

<img src=".img/process.png" alt="프로젝트 프로세스" width="1000"/>

## 🛠️ 기술 스택

### Frontend

<img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white" alt="Next.js" /> <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" /> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" /> <img src="https://img.shields.io/badge/Recoil-3578E5?style=for-the-badge&logo=recoil&logoColor=white" alt="Recoil" /> <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" /> <img src="https://img.shields.io/badge/npm-CB3837?style=for-the-badge&logo=npm&logoColor=white" alt="npm" /> <img src="https://img.shields.io/badge/ESLint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white" alt="ESLint" /> <img src="https://img.shields.io/badge/PostCSS-DD3A0A?style=for-the-badge&logo=postcss&logoColor=white" alt="PostCSS" />

### Backend

<img src="https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" /> <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white" alt="Spring Boot" /> <img src="https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=spring-security&logoColor=white" alt="Spring Security" /> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
<img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis" /> <img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" alt="JWT" /> <img src="https://img.shields.io/badge/Gradle-02303A?style=for-the-badge&logo=gradle&logoColor=white" alt="Gradle" /> <img src="https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black" alt="Swagger" />

### AI

<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"> <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"> <img src="https://img.shields.io/badge/Celery-37814A?style=for-the-badge&logo=celery&logoColor=white"> <img src="https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white"> <img src="https://img.shields.io/badge/LangChain-00C853?style=for-the-badge&logo=langchain&logoColor=white"> <img src="https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white"> <img src="https://img.shields.io/badge/Chroma-4B0082?style=for-the-badge&logo=chroma&logoColor=white"> <img src="https://img.shields.io/badge/Poetry-60A5FA?style=for-the-badge&logo=poetry&logoColor=white">

### Infrastructure & DevOps

<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"> <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white"> <img src="https://img.shields.io/badge/Amazon_AWS-232F3E?style=for-the-badge&logo=aws&logoColor=white"> <img src="https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white"> <img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white"> <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white">

## 💻 프로젝트 결과물

### 면접 전 음성·오디오·카메라 확인 기능

<img src=".img/12.png" alt="면접 전 화면" width="1000"/>

### 면접 기능

<img src=".img/13.png" alt="면접 화면" width="1000"/>

### 면접 결과 및 피드백

<div style="display: flex; gap: 16px;">
  <img src=".img/14.png" alt="면접 결과" width="49%"/>
  <img src=".img/15.png" alt="면접 피드백" width="49%"/>
</div>
</p>
<img src=".img/16.png" alt="면접 화면" width="1000"/>
