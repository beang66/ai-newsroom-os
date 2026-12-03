# AI Newsroom OS

> **취재의 맥락을 잃지 않고, 한 편의 기사를 완성하다.**

기자의 취재자료 수집, 녹취, 근거 검증, 기사 작성, 플랫폼별 콘텐츠 제작과 보관을 하나의 기사 ID로 연결하는 **Windows 로컬 설치형 뉴스룸 워크스페이스**입니다. 민감한 원고와 취재자료는 암호화 저장소에 두고, AI는 기자의 편집과 검증을 보조합니다.

[![GitHub Releases](https://img.shields.io/badge/Windows-Releases-24292f?style=for-the-badge&logo=github)](https://github.com/beang66/ai-newsroom-os/releases)
[![Architecture](https://img.shields.io/badge/Architecture-Documentation-354968?style=for-the-badge)](docs/architecture/)
[![Project Report](https://img.shields.io/badge/Project_Report-HTML-00828A?style=for-the-badge)](docs/project-report.html)

**[프로젝트 보고서 원본 (HTML)](docs/project-report.html)** · [HTML 다운로드](https://raw.githubusercontent.com/beang66/ai-newsroom-os/main/docs/project-report.html)

![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=flat-square&logo=nodedotjs)
![SQLCipher](https://img.shields.io/badge/Storage-SQLCipher-003B57?style=flat-square)
![Supabase](https://img.shields.io/badge/Supabase-Auth%20%26%20Storage-3ECF8E?style=flat-square&logo=supabase)

<div align="center"><img src="docs/images/screen-writer.webp" width="95%" alt="AI Newsroom OS 기사 작성 화면"></div>

**Team Finally · 팀장 / 안정빈 — 제품 기획, 데이터 구조 설계, 데스크·데이터맵·보관함·권한 설계 및 통합**

| 핵심 작업 화면 | 제작팀 | 프론트엔드 회귀 테스트 | 빌드 모듈 |
| :---: | :---: | :---: | :---: |
| 6개 | 5인 | 99/99 통과 | 2,005개 |

| 취재·정리 | 기사 편집·검증 | 플랫폼 제작 | 지식 관리 |
| --- | --- | --- | --- |
| 녹음 전사<br>화자별 편집<br>근거자료 수집 | 원고 작성<br>AI 제목·부제 제안<br>문장별 근거 검토 | Instagram·Threads<br>카드뉴스 편집<br>검수·내보내기 | 기사·자료 관계 탐색<br>검토 우선순위<br>버전·보관·공유 |

<a id="contents"></a>
## 📑 목차

1. [프로젝트 개요](#overview)
2. [기획 배경](#problem)
3. [기술 스택과 배포 구조](#architecture)
4. [주요 화면](#features)
5. [AI 처리 흐름과 보호 장치](#ai-flow)
6. [해석 원칙](#principles)
7. [기술적 의사결정](#decisions)
8. [프로젝트 구조와 데이터 모델](#data)
9. [설치 및 실행](#setup)
10. [검증 결과](#verification)
11. [회고와 향후 계획](#retrospective)
12. [프로젝트 보고서 전체 장표](#slides)
13. [라이선스](#license)

<a id="overview"></a>
## 📋 프로젝트 개요

| 항목 | 내용 |
| --- | --- |
| 목표 | 취재에서 송고·보관까지 기사 단위의 맥락과 근거를 유지하는 작업 공간 |
| 대상 | 개인 기자, 에디터, 뉴스 제작팀 |
| 원칙 | 로컬 데이터 통제, 근거 추적, 기자의 최종 편집 판단, 명시적인 자료 관계 |
| 팀 | Team Finally · 5인 |
| 담당 | 안정빈: 제품·데이터 설계, 데스크·데이터맵·보관함·접근 권한, 통합 |
| 실행 환경 | Windows 데스크톱(pywebview/WebView2), 브라우저 개발 환경 |
| 기술 문서 | [제품 정의](PRODUCT.md) · [운영 모델](docs/PROJECT_OPERATING_MODEL_v1.0.md) · [저장 설계](docs/STORAGE_DESIGN.md) |

### 👥 팀별 역할

| 이름 | 역할 | 담당 |
| --- | --- | --- |
| 안정빈 | Product / Integration | 제품·데이터 설계, 데스크·데이터맵·보관함·접근 권한 |
| 강창희 | App Core / AI | 앱 통합, 팩트체크, 계정·보안·백업 |
| 박소현 | UI/UX / Transcript | 전체 화면 UI/UX, STT·녹취 |
| 고서연 | Authoring / Media | 기사 작성·저장·송고, 제목·부제, 사진 |
| 이정민 | Distribution | 플랫폼 원고·카드뉴스, 검수, Renderer |

<a id="problem"></a>
## 🎯 기획 배경

| 문제 | 왜 문제인가 | 해결 |
| --- | --- | --- |
| 취재자료와 원고가 별도 도구에 분산 | 기사 수정 시 근거와 맥락을 다시 찾아야 함 | 기사 ID에 자료·녹취·원고·고정본 연결 |
| 검증할 문장이 본문 안에 흩어짐 | 어떤 근거를 확인해야 하는지 추적하기 어려움 | 문장 단위 추출·검색·근거 판정 |
| 플랫폼별 반복 편집 | 기사 원문과 파생 문안이 달라질 수 있음 | 고정본 기반 플랫폼 변환·검수 |
| 자료가 늘어나면서 관계 파악이 어려움 | 다음에 읽을 자료와 누락된 링크가 불분명 | 데이터맵의 직접·간접 관계, 검토 우선순위, 다음 행동 |
| 민감한 취재자료의 외부 노출 우려 | 파일 보관·전송·권한 관리가 필요 | 계정별 SQLCipher 저장소 및 인증된 프록시 |

```mermaid
flowchart LR
  subgraph Gather["취재"]
    A["자료 가져오기"] --> B["녹취·발언 정리"]
  end
  subgraph Edit["편집"]
    C["기사 작성"] --> D["근거 검토"]
    D --> E["원고 수정·확정"]
    D --> C
  end
  subgraph Distribute["제작·보관"]
    F["고정본"] --> G["플랫폼 문안·카드"]
    G --> H["검수·내보내기"]
  end
  B --> C
  E --> F
  H --> I["보관함"]
  A --> J["데이터맵"]
  I --> J
  J --> C
```

<a id="architecture"></a>
## 🏗️ 기술 스택과 배포 구조

| 계층 | 기술 | 역할 |
| --- | --- | --- |
| Frontend | React 19, Vite 8, Tailwind CSS 4, lucide-react | 6개 작업 화면, 공통 UI 및 API 어댑터 |
| Desktop | Python, pywebview, WebView2, PyInstaller | 로컬 앱 실행 및 Windows 패키징 |
| App Core | Python, HTTP / IPC | 기사·자료·인증·저장·AI·작업 관리 |
| Storage | SQLCipher, keyring | 계정별 암호화 저장소와 기기 키 |
| AI | ONNX Runtime, KeT5, KoBART, OpenAI, CLOVA Speech, Cloudflare Workers AI | 제목·부제, 검색·판정, 녹취와 요약 |
| Platform Generator | Node.js, Express, Playwright | 플랫폼 문안·카드 검수와 이미지 렌더링 |
| Cloud | Supabase, Render | 인증, 공유·백업, 외부 API 프록시 |
| Media | Unsplash, PDF·HWP 계열 파서 | 사진 탐색 및 취재자료 텍스트 추출 |

```mermaid
flowchart TB
  subgraph Client["Windows / 개발 브라우저"]
    UI["React UI"] --> API["src/api"]
    API -->|HTTP 또는 IPC| Core["Python App Core"]
    Core --> Vault[("SQLCipher Vault")]
    Core --> Models["로컬 ONNX 모델"]
    Core --> Generator["Node.js 플랫폼 변환기"]
  end
  subgraph Remote["원격 서비스"]
    Proxy["Render 인증 프록시"] --> AI["OpenAI / CLOVA / Workers AI"]
    Proxy --> Media["Unsplash / CMS"]
    Auth["Supabase Auth / Storage"]
  end
  Core --> Proxy
  Core --> Auth
  Generator --> Core
```

- UI의 코어 접근은 `src/api/`에 집중시키고 HTTP와 IPC를 분리한다.
- 인증 토큰 및 외부 서비스 접근은 코어와 서버에서 처리한다. 외부 API 키는 원격 프록시 환경 변수로 관리한다.
- [OpenAPI 계약](docs/architecture/OPENAPI_v0.8.yaml) · [코어 통합 계약](docs/architecture/CONTRACT_ALIGNMENT_v0.8.md) · [Render Blueprint](render.yaml)

<a id="features"></a>
## ✨ 주요 화면

### 🗓️ 오늘의 데스크

저장된 기사 상태, 마감, 처리할 작업을 요약한다. 상태별 항목을 선택하면 대응하는 작업 화면이나 필터가 적용된 보관함으로 이동한다. 구현: [DeskView](src/components/DeskView.jsx).

### ✍️ 기사 작성과 팩트체크

<p align="center"><img src="docs/images/screen-writer.webp" width="48%" alt="기사 작성"><img src="docs/images/screen-factcheck.webp" width="48%" alt="팩트체크"></p>

- 제목·부제·본문을 편집하고 AI 제안을 선택하거나 수정한다. 사진 검색, 출처 표기, 비율 조정과 모자이크를 지원한다.
- 원고를 검토할 문장으로 나누고 등록 자료에서 관련 근거를 검색해 확인할 수 있게 한다.
- 자동 저장은 작업본, 수동 저장은 리비전, 송고는 CMS 성공 응답과 연결해 구분한다.

구현: [ArticleWriter](src/components/ArticleWriter.jsx) · [FactCheckDrawer](src/components/FactCheckDrawer.jsx).

### 🎙️ 인터뷰·녹취

<p align="center"><img src="docs/images/screen-interview.webp" width="90%" alt="인터뷰·녹취"></p>

CLOVA Speech로 전사하고 화자·발언·폴더 단위로 내용을 정리한다. 필요한 발언을 기사 작성 화면으로 전달하며 긴 녹취는 분할 요약 후 통합한다. 구현: [InterviewStudio](src/components/interview/InterviewStudio.jsx).

### 📰 콘텐츠 변환

<p align="center"><img src="docs/images/screen-convert.webp" width="90%" alt="콘텐츠 변환"></p>

- 기사 고정본을 기준으로 Instagram·Threads 문안과 카드뉴스를 만든다.
- 원문과 생성 결과를 비교 검수하고 문안·사진·디자인을 수정한다.
- 카드별 JPG 렌더링, 수정 카드의 재렌더링, 실패 카드 재시도를 지원한다.

구현: [PlatformStudio](src/components/PlatformStudio.jsx) · [card renderer](platform-generator/card-renderer.js).

### 🕸️ 데이터맵

<p align="center"><img src="docs/images/screen-datamap.webp" width="90%" alt="데이터맵 관계 탐색"></p>

**자료를 보여 주는 그래프에서, 다음 검토 행동을 선택하는 작업 도구로.**

- 기사·취재자료·녹취·Markdown 링크를 실제 저장된 관계에 따라 탐색하고, 링크·백링크·미해결 링크를 확인한다.
- 노드를 선택하면 연결 맥락, 관련 프로젝트, 직접 연결 자료와 관련 자료를 구분하고 자료 열기 및 관련 노드 이동을 제안한다.
- 자료별 우선 검토·일반·나중 등 사용자 지정 우선순위를 저장하고 직접 연결과 간접 연결을 시각적으로 구분한다. 우선순위는 작업 순서이며 관련성 점수나 진실성 점수가 아니다.

구현: [DataMapView](src/features/data-map/DataMapView.jsx) · [ContextPanel](src/features/data-map/components/ContextPanel.jsx) · [reviewPriority](src/features/data-map/domain/reviewPriority.js).

### 🗂️ 보관함과 환경 설정

<p align="center"><img src="docs/images/screen-archive.webp" width="48%" alt="보관함"><img src="docs/images/screen-settings.webp" width="48%" alt="환경 설정"></p>

원고·송고본을 구분하고 검색·필터·미리보기·휴지통 복구를 제공한다. 기사 공유 권한(owner·viewer·importer), 로컬 AI 엔진, 암호화 백업과 복구를 관리한다.

구현: [ArchiveView](src/components/ArchiveView.jsx) · [SettingsView](src/components/SettingsView.jsx).

<a id="ai-flow"></a>
## ⚙️ AI 처리 흐름과 보호 장치

### 🔎 문장 단위 근거 검토

```mermaid
sequenceDiagram
  actor J as 기자
  participant UI as 편집 화면
  participant C as App Core
  participant R as 근거 검색
  participant V as 판정기
  J->>UI: 기사와 근거자료 선택
  UI->>C: 문장 검토 요청
  C->>R: 주장 추출 및 후보 검색
  R-->>C: 의미·키워드 검색 후보
  C->>V: 주장과 근거 후보
  V-->>C: 판정 및 근거
  C-->>UI: 문장별 검토 결과
  UI-->>J: 근거 확인 및 원고 수정
```

| 모듈 | 역할 | 구현 |
| --- | --- | --- |
| 제목·부제 보조 | 로컬 모델과 원격 생성 경로, 후보 제안 | [headline.py](article_editor/app/core/ai/headline.py) |
| RAG 검증 | 의미 검색(DenseFly), BM25 후보를 RRF로 융합하고 근거를 판정 | [retrieval.py](article_editor/app/core/ai/factcheck/retrieval.py), [fusion.py](article_editor/app/core/ai/factcheck/fusion.py) |
| 녹취 및 요약 | CLOVA 전사, 긴 녹취 분할·통합 요약 | [router.py](article_editor/app/core/ai/router.py), [clova_speech.py](article_editor/app/core/ai/clova_speech.py) |
| 플랫폼 제작 | 기사 고정본 기반 문안 생성·원문 근거 검수 | [draft-validator.js](platform-generator/draft-validator.js) |

### 🛡️ 승인·실패·비용 제어

```mermaid
flowchart TD
  A["기자 요청"] --> B{"기능·설정·권한 충족?"}
  B -->|아니오| C["오류·설정 안내 / 수동 편집"]
  B -->|예| D["AI 요청 또는 로컬 모델"]
  D --> E{"응답 유효?"}
  E -->|아니오| F["실패 표시 / 재시도"]
  E -->|예| G["결과 제시"]
  G --> H["기자 검토·수정"]
  H --> I["저장 / 내보내기 / 송고 요청"]
  I --> J{"CMS 송고 성공?"}
  J -->|예| K["송고 완료 기록"]
  J -->|아니오| L["송고 미완료 유지"]
```

| 보호 장치 | 동작 및 범위 |
| --- | --- |
| 사용자 승인 | AI 후보·검수 결과를 기자가 확인하고 수정하며 CMS 성공 응답과 송고 기록을 분리 |
| 전사 비용 한도 | 로컬 계정 저장소 기준 기본 파일당 20분·월 20분; `CLOVA_MAX_FILE_MINUTES`, `CLOVA_MONTHLY_MINUTES` 설정으로 제어. 여러 PC의 사용량을 합산하지 않음 |
| 프록시 제한 | Render 설정의 일반 요청 기본 120회/분, CLOVA 기본 5회/분·동시 2건 |
| 모델 선택 | ONNX 설치 및 AI 엔진 설정에 따라 로컬 제목·부제 보조 경로 선택. 일부 최종 생성·요약은 원격 AI 필요 |
| 키·서비스 장애 | 원격 기능은 인증 및 설정이 필요하며 실패 시 오류를 반환한다. 원고 수동 편집과 로컬 자료 관리를 AI 생성과 분리 |
| 데이터 보호 | SQLCipher, 계정별 키, 암호화 백업. 외부 AI 요청 시 해당 기능에 필요한 데이터는 서비스로 전송될 수 있음 |
| 카드 렌더 장애 | 성공 카드 재사용, 실패 카드만 재시도. 변경된 카드만 준비 상태 해제 |

<a id="principles"></a>
## 📏 해석 원칙

| 할 수 있는 말 | 할 수 없는 말 |
| --- | --- |
| 등록 근거에서 해당 주장과 관련된 내용을 찾았다 | 모든 외부 사실의 진위를 확인했다 |
| 데이터맵은 기사·자료의 저장된 관계를 보여 준다 | 그래프 연결 수가 자료의 신뢰도나 중요도를 증명한다 |
| 검토 우선순위는 기자가 지정한 작업 순서다 | AI가 자료의 진실성을 점수화했다 |
| 회귀 테스트로 정해진 동작과 계약을 확인했다 | 실제 기자의 작업시간 절감이나 AI 정확도가 입증되었다 |
| 고정본을 사용해 파생 콘텐츠의 원문을 추적한다 | 생성 문안이 언제나 정확하고 자동 송고가 보장된다 |

<a id="decisions"></a>
## 💡 기술적 의사결정

| 항목 | 채택안 | 비교 가능한 대안 | 이유 |
| --- | --- | --- | --- |
| 작업 단위 | 기사 ID 및 고정본 | 파일 단위 별도 관리 | 자료·원고·파생 콘텐츠의 동일한 출처 추적 |
| 데이터 저장 | 계정별 로컬 SQLCipher | 평문 파일 또는 클라우드 우선 DB | 취재자료의 로컬 통제와 암호화 |
| UI 통합 | 공통 Core API, HTTP/IPC 어댑터 | 화면별 직접 API 호출 | 데스크톱과 개발 브라우저에서 계약 일관성 유지 |
| 근거 검색 | 의미·키워드 검색 및 순위 융합 | 단일 검색 방식 | 표현 차이와 고유명사·키워드를 함께 고려 |
| 데이터맵 | 실제 연결 + 사용자 지정 검토 우선순위 | 유사성 기반 자동 연결·자동 점수 | 추정 관계와 취재 근거를 혼동하지 않음 |
| 생성 및 송고 | 고정본·검수·CMS 성공 기록 분리 | AI 결과 자동 발행 | 기자의 편집 판단과 발행 이력 보존 |
| 배포 | Windows 앱 + 인증된 원격 프록시 | 전체 SaaS 배포 | 로컬 자료 보관과 서버 비밀 관리 분리 |

비교 열은 현재 구조의 설계 트레이드오프이며 과거에 모든 대안을 구현했다는 뜻은 아니다.

<a id="data"></a>
## 📂 프로젝트 구조와 데이터 모델

```text
ai-newsroom-os/
├── src/
│   ├── api/                     # HTTP·IPC, Core API 계약
│   ├── components/              # 데스크·기사·녹취·변환·보관함
│   ├── features/data-map/       # 그래프·맥락 패널·검토 순서
│   └── lib/                     # 카드·원고·전사 상태와 편집 로직
├── article_editor/
│   ├── app/core/                # 인증·저장·AI·공유·작업 관리자
│   ├── dev/tests/               # 계약·회귀·UI·Python 테스트
│   ├── integration/             # Supabase SQL 및 공통 계약
│   └── packaging/               # Windows 패키징
├── platform-generator/          # 플랫폼 변환·검수·렌더링
├── backend/                     # 인증 및 외부 API 프록시
├── research/factcheck-judge/    # 판정 모델 연구
├── docs/                        # 화면·ERD·OpenAPI·저장 설계
└── render.yaml                  # 원격 프록시 배포 정의
```

### 🗄️ 핵심 데이터 관계

```mermaid
flowchart LR
  A["기사 ID"] --> B["작업본 / 리비전"]
  A --> C["취재자료 / 사진"]
  A --> D["연결된 녹취"]
  B --> E["고정본"]
  E --> F["플랫폼 변환 결과"]
  B --> G["CMS 송고 기록"]
  C --> H["데이터맵"]
  D --> H
  A --> H
  N["Markdown 문서"] --> L["명시 링크 / 백링크"]
  L --> H
```

| 데이터 | 저장·관계 |
| --- | --- |
| 기사·리비전·고정본 | 기사 ID를 기준으로 작업본·저장 이력·파생 콘텐츠 원문을 구분 |
| `sources` | 취재자료 원본 및 추출 텍스트 |
| `transcripts` | 녹음 및 전사 |
| `media`, `media_assets` | 사진 및 편집 자산 |
| `knowledge_files`, `knowledge_links` | 가져온 Markdown 문서와 명시 링크 |
| 검토 우선순위 | 워크스페이스 범위의 사용자 지정 로컬 상태 |
| `app_meta` | 전사 시간 등 앱 메타데이터 |

[상세 ERD](docs/architecture/ERD_v0.8.md) · [저장 설계](docs/STORAGE_DESIGN.md) · [데이터맵 통합](docs/architecture/DATA_MAP_INTEGRATION.md)

<a id="setup"></a>
## 🚀 설치 및 실행

### 💻 방법 1 — Windows 데스크톱

Python 3.10+, Node.js, Windows WebView2가 필요하다.

```powershell
git clone https://github.com/beang66/ai-newsroom-os.git
cd ai-newsroom-os
.\article_editor\start_window_fresh.bat
```

배치 파일은 프로젝트 의존성을 준비하고 UI를 빌드한 뒤 데스크톱 창을 실행한다. 패키징 방법은 [Windows 패키징 문서](article_editor/packaging/README.md)를 참고한다.

### 🧪 방법 2 — 브라우저 개발

저장소 루트에서 터미널 두 개를 사용한다.

```powershell
# 터미널 1: App Core (8765)
cmd /c article_editor\scripts\ensure_storage_deps.bat
py -3 .\article_editor\app\server.py
```

```powershell
# 터미널 2: UI (5173)
npm ci
npm run dev
```

[http://127.0.0.1:5173](http://127.0.0.1:5173)에서 UI를 연다. 개발용 플랫폼 편집실이 필요하면 별도 터미널에서 실행한다.

```powershell
cd platform-generator
npm ci
npm start
```

### 🔑 환경 변수

프론트 설정은 [루트 .env.example](.env.example), 코어 설정은 [article_editor/.env.example](article_editor/.env.example), 프록시 설정은 [backend/.env.example](backend/.env.example)을 참고한다.

| 위치 / 변수 | 필요 여부 | 설명 및 미설정 시 동작 |
| --- | --- | --- |
| UI · `VITE_DATA_MAP_MODE` | 선택 | demo / api 모드; 예제는 demo |
| UI · `VITE_WORKSPACE_ID` | 연동 시 | Core 세션·기사 맥락의 워크스페이스 ID |
| UI · `VITE_CORE_BASE_URL` | 선택 | 비우면 같은 출처 사용 |
| Core · `AI_BACKEND_URL` | 원격 기능 | 원격 AI 프록시 주소 |
| Proxy · `OPENAI_API_KEY` | 원격 생성 시 | 미설정 시 해당 AI 기능 사용 불가 |
| Proxy · `CLOVA_SPEECH_INVOKE_URL`, `CLOVA_SPEECH_SECRET_KEY` | 전사 시 | 미설정 시 CLOVA 전사 불가 |
| Proxy · `SUPABASE_URL`, `SUPABASE_ANON_KEY` | 인증 시 | 인증·권한 검사 |
| Proxy · `CF_ACCOUNT_ID`, `CF_API_TOKEN` | Workers AI 사용 시 | 해당 원격 모델 설정 |
| Proxy · `UNSPLASH_ACCESS_KEY` | 사진 검색 시 | 미설정 시 Unsplash 검색 불가 |
| Proxy · `CMS_PUBLISH_URL`, `CMS_BEARER_TOKEN`, `CMS_ALLOWED_EMAILS` | CMS 송고 시 | 송고 대상·인증·허용 계정 |

### ☁️ 배포

- Render: [render.yaml](render.yaml) Blueprint로 원격 프록시 구성. [프록시 운영 문서](backend/README.md) 참고.
- Supabase: [기본 SQL](article_editor/integration/supabase_setup.sql), [기사 공유](article_editor/integration/supabase_article_shares.sql), [전송 버킷](article_editor/integration/supabase_transfer_bucket.sql) 설정.
- Windows: `npm run build` 결과를 `article_editor/app/frontend/`에 생성하고 PyInstaller 패키징에 사용한다.

<a id="verification"></a>
## ✅ 검증 결과

| 항목 | 방법 | 결과 |
| --- | --- | --- |
| 의존성 설치 | `npm ci --no-audit --no-fund` | 성공 |
| API 경계 및 회귀 테스트 | `npm test` | 99개 통과, 실패 0 |
| 데이터맵 | 위 테스트의 그래프 투영·직접/간접 관계·우선순위·워크스페이스 범위 | 통과 |
| 저장·전송·플랫폼 상태 | 위 테스트의 암호화 백업·계약·카드 재렌더링 등 | 통과 |
| 빌드 | `npm run build` | Vite 8.3.1, 2,005 모듈 변환, 성공 |
| 빌드 최적화 | Vite 빌드 로그 | 정적·동적 import 중복 경고 1종 |
| 외부 API·실환경 | 실제 인증·CMS·STT 호출, EXE 설치, 전체 UI E2E 및 현업 효과 측정 | 검증 범위 외 |

### 🧰 테스트 명령

```powershell
npm test
npm run build
npm test --prefix platform-generator
$env:PYTHONPATH = "$pwd\article_editor\.runtime"
npm --prefix article_editor run test:python
npm run test:ui
```

[팀 테스트 가이드](docs/team/TEAM_TEST_GUIDE.md) · [기존 편집기 테스트 기록](article_editor/TEST_REPORT.md)

<a id="retrospective"></a>
## 📈 회고와 향후 계획

### 🧩 해결한 문제

| 문제 | 원인 | 해결 |
| --- | --- | --- |
| 데이터맵에서 노드를 선택한 뒤 다음 행동이 불명확 | 관계 시각화와 편집 작업의 연결 부족 | 맥락 패널에 다음 행동·직접 연결 자료·검토 우선순위 추가 |
| 원고·파생 콘텐츠의 관계 추적 | 수정 가능한 원고와 플랫폼 결과의 생명주기 차이 | 기사 ID와 고정본을 기준으로 생성·검수 상태 연결 |
| 사진·카드 수정 후 불필요한 재렌더링 | 결과 단위 준비 상태 필요 | 카드별 준비 상태 및 실패 카드 재시도 |
| 저장과 송고 상태 혼동 | 편집 상태와 외부 시스템 성공 여부가 다름 | 작업본·리비전·CMS 송고 기록 분리 |

### 🗺️ 남은 중요한 문제

| 문제 | 왜 중요한가 | 다음 행동 / 완료 기준 |
| --- | --- | --- |
| 근거 판정 품질과 누락 | 잘못된 판정은 편집 결정을 오도할 수 있음 | 기사 유형별 평가셋으로 근거 정확도·누락·오탐을 측정 |
| 기자 업무 성과 | 기능 테스트가 사용성·시간 절감을 증명하지는 않음 | 동일 과업의 기존/개선 흐름 비교, 완료율·시간·오류 측정 |
| 외부 서비스 운영 | 실제 인증·한도·장애가 제작 흐름에 영향 | STT·AI·CMS별 성공/실패 및 복구 E2E 수행 |
| 다중 기기 사용량 | 로컬 전사 한도는 전체 서비스 비용을 합산하지 않음 | 공급자 사용량 및 서버 집계 한도 검증 |

| Keep | Problem | Try |
| --- | --- | --- |
| 기사 단위 데이터 모델과 편집 판단의 분리 | 검증 품질·실환경 연결·실사용 효과의 정량 근거 부족 | 근거 평가셋, 기자 과업 테스트, 외부 API 장애 시나리오를 연결 |

<a id="slides"></a>
## 🎞️ 프로젝트 보고서 전체 장표

[프로젝트 보고서 원본 HTML](docs/project-report.html) · 최종 보고서(2026.11)의 재구성본 62장. 보고서에 기록된 검증 수치는 해당 발표 당시의 결과이며, 위 검증 결과는 별도의 최신 회귀 테스트 결과입니다.

<details open>
<summary><strong>프로젝트 보고서 — 전체 62장 펼치기 / 접기</strong></summary>

![01 · 반복은 줄이고,취재에 더 가까이.](docs/slides/01.jpg)

![02 · 원고는 끝났는데,퇴근은 아직입니다](docs/slides/02.jpg)

![03 · AI 도구는 많지만,기자의 업무에 특화된 AI는 부족합니다](docs/slides/03.jpg)

![04 · 기능을 연결하려면,먼저 데이터가 연결되어야 합니다.](docs/slides/04.jpg)

![05 · 로그인부터 송고·변환까지, 실제 작업 경로](docs/slides/05.jpg)

![06 · 핵심 기능 워크플로](docs/slides/06.jpg)

![07 · 만들었고, 현업 기자 5명이 직접 써 봤습니다](docs/slides/07.jpg)

![08 · 사용자 테스트 — 현업 기자 5명, 10.13–10.27](docs/slides/08.jpg)

![09 · 참여자별 점수와 핵심 의견](docs/slides/09.jpg)

![10 · 확인된 가치와 다음 개선 순서](docs/slides/10.jpg)

![11 · 기술 테스트 — 회귀 121건 통과, 변환기 의존성이 남은 게이트](docs/slides/11.jpg)

![12 · 근거가 후보 안에 들어와야 판정기가 맞힐 수 있습니다](docs/slides/12.jpg)

![13 · 평가 기준을 바꾸고, 큰 표는 찾은 행만 보냅니다](docs/slides/13.jpg)

![14 · 설치 파일에서 첫 모델 준비까지](docs/slides/14.jpg)

![15 · 릴리스 판정 — 보안 P0·P1은 해결, 변환기 게이트만 남았습니다](docs/slides/15.jpg)

![16 · 기사 공유와 접근 권한 — 화면이 아니라 DB가 판정합니다](docs/slides/16.jpg)

![17 · 로그인](docs/slides/17.jpg)

![18 · 오늘의 데스크](docs/slides/18.jpg)

![19 · 기사 작성·사진 편집](docs/slides/19.jpg)

![20 · 팩트체크·근거 검증](docs/slides/20.jpg)

![21 · 인터뷰 & 오디오](docs/slides/21.jpg)

![22 · 콘텐츠 변환](docs/slides/22.jpg)

![23 · 데이터맵](docs/slides/23.jpg)

![24 · 기사 보관함](docs/slides/24.jpg)

![25 · 환경 설정](docs/slides/25.jpg)

![26 · 조사에 참여한 현업 9명](docs/slides/26.jpg)

![27 · 현업 조사에 사용한 설문지](docs/slides/27.jpg)

![28 · 현업의 목소리로문제를 더확신하게되었습니다](docs/slides/28.jpg)

![29 · 만들면서, 제품의 정의가 바뀌었습니다](docs/slides/29.jpg)

![30 · 조사에서 사용자 테스트까지,7주 동안 기사 한 건의 흐름을 완성했습니다.](docs/slides/30.jpg)

![31 · 기능 담당을 넘어,통합 책임까지 정의했습니다.](docs/slides/31.jpg)

![32 · 어려운 건 모델이 아니라 연결이었습니다](docs/slides/32.jpg)

![33 · 오류 수정 기록 — 보안과 인증](docs/slides/33.jpg)

![34 · 오류 수정 기록 — 저장과 데이터 정합성](docs/slides/34.jpg)

![35 · 중간 점검 피드백을 이렇게 반영했습니다](docs/slides/35.jpg)

![36 · 증빙: PR과 커밋](docs/slides/36.jpg)

![37 · 프로젝트 회고 — 다섯 명이 돌아본 7주](docs/slides/37.jpg)

![38 · UI에서 Windows EXE까지,하나의 App Core로 연결합니다.](docs/slides/38.jpg)

![39 · 프론트·로컬 Core·AI·인프라를 만든 기술](docs/slides/39.jpg)

![40 · 기술 스택 — 프론트엔드와 데스크톱·로컬 코어](docs/slides/40.jpg)

![41 · 기술 스택 — 플랫폼 변환기·원격 프록시·외부 서비스](docs/slides/41.jpg)

![42 · 프로젝트 파일 구조 — 최상위와 메인 UI](docs/slides/42.jpg)

![43 · 프로젝트 파일 구조 — 코어·변환기·문서](docs/slides/43.jpg)

![44 · 로컬 ERD — 기사·자료·녹취·변환을 계정별 SQLCipher에](docs/slides/44.jpg)

![45 · 클라우드 ERD와 목표 ERD](docs/slides/45.jpg)

![46 · 로컬 스키마 v8과 Supabase 스크립트](docs/slides/46.jpg)

![47 · 자동 저장 · 수동 저장 · 송고의 역할 분리](docs/slides/47.jpg)

![48 · AI 모델은 어디서 돌고, 무엇을 학습했나](docs/slides/48.jpg)

![49 · API 명세 — 화면은 Core 계약 하나만 부릅니다](docs/slides/49.jpg)

![50 · 화면과 소스 파일](docs/slides/50.jpg)

![51 · 근거 검색: DenseFly + BM25를 RRF로 합치기](docs/slides/51.jpg)

![52 · 제목·부제 환각 차단: 근거에 없는 수치 걸러내기](docs/slides/52.jpg)

![53 · 플랫폼 변환: 인용은 AI가 아니라 코드가 확인합니다](docs/slides/53.jpg)

![54 · 데이터맵: 취재자료 연관도 점수](docs/slides/54.jpg)

![55 · 팩트체크는 자료 전체 대신,필요한 근거만 봅니다.](docs/slides/55.jpg)

![56 · 근거 검색과 판정: 후보를 좁히고 충돌은 보류](docs/slides/56.jpg)

![57 · 기자 한 명이 월 70분만 아껴도 구독료를 회수합니다](docs/slides/57.jpg)

![58 · 기사 1건 비용: 청구 기록이 없어 단가로 추정했습니다](docs/slides/58.jpg)

![59 · 팀 구독으로 시작해 연동·보안으로 확장](docs/slides/59.jpg)

![60 · 유료화는 판매보다 반복 사용에서 시작합니다](docs/slides/60.jpg)

![61 · 다음 목표는 기능이 아니라 실무 검증입니다](docs/slides/61.jpg)

![62 · Thank you.](docs/slides/62.jpg)

</details>

<a id="license"></a>
## 📄 라이선스

[저작권 및 이용 허락 안내](COPYRIGHT.md)

프로젝트 전체에 대한 별도 LICENSE 파일은 제공되지 않는다. 공개 저장소라는 사실만으로 재배포·상업적 이용 권한이 부여되는 것은 아니다. 외부 모델·데이터의 권리 조건은 [팩트체크 연구 라이선스](research/factcheck-judge/LICENSES.md)를 참고한다.

Copyright © Team Finally 및 각 기여자.
