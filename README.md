# 👋 AI Service Developer

> **공공 AI 사업에서 AI 서비스를 설계부터 구축·납품·운영까지 맡아 온 개발자입니다.**<br>
> 한국관광공사·외교부 콜센터 사업에서 **LLM 상담 요약·분류, 상담 지식 RAG, AI Gateway, 다국어 실시간 STT** 등<br>
> 현장 업무에 바로 붙는 AI 서비스를 만들었고, 폐쇄망·공공기관 환경의 제약 안에서 끝까지 운영해 왔습니다.

[![Email](https://img.shields.io/badge/Email-choi.debugs.y@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:choi.debugs.y@gmail.com)
<!-- TODO: 블로그·LinkedIn이 있으면 뱃지 1~2개 추가 -->

---

## 💡 What I Do

| 영역 | 하는 일 |
|:--|:--|
| 🧩 **AI 서비스 구축** | 기존 업무 시스템에 AI 기능을 붙여 구축 — LLM 통화 요약 · 상담 유형 분류, 로컬 LLM 기반 번역, 다국어 실시간 STT · LID |
| 🔀 **LLM 플랫폼** | AI Gateway — AI 서비스 키 공통 관리 · 가상키 발급으로 AI 보안 확보, LLM 라우팅 / sLLM 온프레미스 서빙 |
| 🔎 **RAG · 지식 구축** | 상담 기록 → LLM 대표질의·답변 생성 · 평가 → RAG 자동 환류, 정형 조회 + Graph RAG 하이브리드 검색 |
| 🤖 **에이전트** | LangGraph 답변 · 검증 에이전트, MCP 툴 서버, 음성으로 대화하는 Voice Agent |
| 🛡️ **AI 품질 · 보안** | 골든셋 평가, 매일 자동 채점 + 사람 승인(HITL), 탈옥 · 프롬프트 인젝션 · 개인정보 방어 |
| ⚙️ **납품 · 운영** | 요구사항 분석 · 기능설계서 작성, 폐쇄망 서버 구축 · 배포, 2선 기술지원 |

---

## 🚀 Featured Projects

### [nadri](https://github.com/r0cketspan/nadri) — 말로 묻고 말로 답하는 관광 안내 Voice AI Agent · `재설계 중`
- **논문 재현**: Full-Duplex 음성 모델의 프론트엔드-백엔드 툴 호출 구조(arXiv:2609.19334)를 한국어 관광 안내로 재현하는 파일럿
- **음성 대화**: 바로 답할 말은 즉시 답하고, 조회가 필요하면 필러("확인해 볼게요")를 먼저 말한 뒤 툴 호출, 말하는 중 **끼어들기** 지원
- **로컬 음성 파이프라인**: VAD · 턴 감지 · STT · TTS를 RTX 4060 8GB 한 장에서 돌리는 구성(모델 선정 중), 부품은 인터페이스로 감싸 교체·비교 가능
- **근거 있는 답변**: 관광 사실은 TourAPI 공공데이터 조회 결과로만 답하고, 툴을 쓴 답은 검증 에이전트가 대조
- **구현된 뒷단**: TourAPI 적재 → LLM Wiki → LightRAG(Graph RAG) → 자체 MCP 툴 서버 (end-to-end 슬라이스 병합 완료)
- `FastAPI` `MCP` `LightRAG` `PostgreSQL+pgvector` `Docker Compose`

### [FootMemo](https://github.com/r0cketspan/FootMemo) — 지식을 모델 파라미터에 기억시키는 MeMo 실험 · `구현 중`
- **MeMo(Memory as a Model)**: 2002–2022 월드컵 지식을 소형 LLM(Qwen2.5-1.5B)에 **QLoRA 4bit 파인튜닝**으로 저장
- **Executive ⇄ Memory**: 범용 LLM이 질문을 분해해 Memory 모델에 하위 질의(최대 3회)를 반복하고 답변 종합
- **학습 데이터 합성**: Reflection QA 5단계 생성 + SQL 기반 사실 QA 자동 검증
- **연구 질문**: RAG 대비 정확도 · 비용 · 다단계 추론에서 어떤 특성을 보이는가
- `PyTorch` `Unsloth` `QLoRA` `Qwen2.5` `FastAPI` `Next.js` `SQLite`

### [debugs-choi-harnes](https://github.com/r0cketspan/debugs-choi-harnes) — 스펙 주도 개발 하네스 (Claude Code 플러그인)
- "OOO 만들어줘" 한 문장을 요구사항 → 아키텍처 → 작업 분해 → 스펙/테스트 → 구현까지 **사람 승인 게이트 5개**로 진행
- AI 코딩 도구를 쓰되 **되돌리기 어려운 결정은 사람이 승인**하도록 만든 개발 프로세스. nadri · FootMemo가 이 하네스로 개발 중

---

## 🏭 Work Experience (2024.08 ~)

| | 프로젝트 | 기간 | 맡은 일 |
|:--:|:--|:--|:--|
| 🟢 | **한국관광공사 관광통역안내시스템 유지보수** | 2026.06 ~ | 연구소 AI 기술지원 — OpenAI LLM 연동으로 상담 요약 · 상담 유형 자동 분류, 상담 후처리 시간 단축 |
| ✅ | **한국관광공사 관광통역안내 STT/RAG 기능개선** | 2026.10 ~ 2026.12 | STT(Faster-Whisper) · LID(ECAPA-TDNN) 파인튜닝, STT/LID AI 평가 기능 도입, STT 기반 RAG 지식 자동 환류 일배치 도입 |
| ✅ | **한국관광공사 AI 콜인프라 교체** | 2026.09 ~ 2026.11 | AI 녹취시스템 — 녹취별 AI 요약 · 실시간 청취(WebSocket) / AI Gateway — AI 서비스 키 공통 관리 + 시스템별 가상키 발급으로 외부 AI 키 미보유(AI 보안) |
| ✅ | **한국관광공사 관광통역안내시스템 STT 및 RAG 구축** | 2025.08 ~ 2026.02 | 8개 언어 실시간 STT 구축, 다국어 LID 구축, RAG 시스템 구축(부분 참여) |
| ✅ | **외교부 영사콜센터 STT 도입** | 2025.08 ~ 2025.12 | 실시간 STT 구축, Gemma3 기반 보정 · 번역 후처리 개발 |

<!-- TODO: 공개 가능한 수치가 있으면 '맡은 일' 끝에 1개씩 (예: LID 정확도 xx% → yy%, 처리 지연 x초 → y초) -->

---

## 🛠️ Tech Stack

| 분야 | 스택 |
|:--|:--|
| **LLM · Agent** | ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square) ![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square) ![Ollama](https://img.shields.io/badge/Ollama_(Gemma3)-000000?style=flat-square&logo=ollama&logoColor=white) |
| **RAG** | ![LightRAG](https://img.shields.io/badge/LightRAG-6A1B9A?style=flat-square) ![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Reranker](https://img.shields.io/badge/bge--reranker-FFD21E?style=flat-square&logo=huggingface&logoColor=black) |
| **Backend · Frontend** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) |
| **AI Model** | ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black) ![Unsloth](https://img.shields.io/badge/Unsloth_(QLoRA)-1F6FEB?style=flat-square) ![Whisper](https://img.shields.io/badge/Whisper_(STT)-412991?style=flat-square) ![ElevenLabs](https://img.shields.io/badge/ElevenLabs_(TTS)-000000?style=flat-square&logo=elevenlabs&logoColor=white) |
| **Data · Infra** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white) |
| **AI Dev Tools** | ![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white) |

---

![snake gif](https://github.com/r0cketspan/r0cketspan/blob/output/github-contribution-grid-snake.svg)
