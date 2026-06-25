# AI 3D Architecture Simulation

DXF 도면을 분석하여 건축 요소를 분류하고, 3D 건축 시뮬레이션과 배치 검토로 연결하는 팀 프로젝트

> 본 저장소는 가천대학교 종합설계 팀 프로젝트를 기반으로 서민혁의 담당 기능과 기술적 기여를 중심으로 재구성한 개인 포트폴리오용 공개 저장소입니다.
>
> 프로젝트 전체는 팀 공동 결과물이며, "개인 담당 및 기여" 항목만 서민혁의 담당 범위를 의미합니다. 원본 팀 저장소의 Git 커밋 이력은 본 저장소에 보존되어 있지 않습니다.

## 1. 프로젝트 개요

이 프로젝트는 CAD/DXF 도면을 입력으로 받아 도면 엔티티와 레이어를 분석하고, 건축 요소 분류 결과를 3D 모델 생성과 Cesium 기반 시각화로 연결하는 건축 시뮬레이션 시스템입니다. 사용자는 DXF 파일을 업로드하고, 백엔드는 도면 파싱, 건물 매스 생성, 규정 검토를 수행하며, 프론트엔드는 3D 지도 위에서 배치 결과를 확인하도록 구성되어 있습니다.

공개 저장소에는 민감정보, 내부 배포 문서, 재배포 권한을 확인할 수 없는 DXF/GLB/데이터셋 파일을 포함하지 않습니다.

## 2. 개인 담당 및 기여 — 서민혁

현재 저장소 코드와 문서에서 확인 가능한 서민혁의 기여 범위는 DXF 분석과 AI 분류·학습 연동 흐름입니다. 다만 일부 학습 모델 구현은 별도 AI 서버 또는 외부 `train.py`와의 연동 형태로 남아 있어, 직접 구현과 연동 근거를 구분했습니다.

| 구분 | 내용 | 서민혁 담당 여부 |
|---|---|---|
| 팀 전체 기능 | DXF 업로드, 3D 건축 시뮬레이션, Cesium 배치 검토 | 팀 공동 |
| 개인 기여 | DXF 엔티티/레이어 특성 분석과 건축 요소 분류 기준 정리 | 개인 담당 또는 개인 담당 범위로 기록 |
| 개인 기여 | RandomForest 기반 레이어 분류 모듈과 규칙 기반 baseline 구조 | 코드 근거 확인 |
| 개인 기여 | HistGradientBoosting, RandomForest, XGBoost 모델 선택 및 하이퍼파라미터를 AI 서버 학습 요청에 전달하는 관리자 UI | 연동 근거 확인 |
| 개인 기여 | 학습·검증 데이터 분할 비율을 재학습 요청에 포함하는 UI | 연동 근거 확인 |
| 연계 기능 | DXF 분석 -> AI 분류 -> 3D 모델 생성 -> Cesium 시각화 흐름 | 팀 기능과 연계 |

주요 근거:

- DXF 엔티티 추출: `ai/src/extractor.py`
- 분류 기준과 RandomForest baseline: `ai/src/config.py`, `ai/src/classifier.py`
- DXF -> 분류 -> GLB 파이프라인: `ai/src/pipeline.py`, `ai/src/exporter.py`
- 관리자 학습 요청 UI: `frontend/components/admin/AIJobModal.tsx`
- 관리자 재학습 트리거: `backend/api/admin_routes.py`, `backend/services/retrain_scheduler.py`

자세한 근거는 `docs/MY_CONTRIBUTIONS.md`에 정리했습니다.

## 3. 개인 기여 상세

### DXF 데이터 및 레이어 분석

DXF에서 `LINE`, `LWPOLYLINE`, `CIRCLE`, `ARC`, `TEXT`, `INSERT`, `DIMENSION` 등 주요 엔티티를 추출하고, 레이어명과 길이, 좌표, 반경, 꼭지점 수 등 분류와 3D 생성에 필요한 속성을 DataFrame으로 구성합니다.

관련 코드: `ai/src/extractor.py`, `ai/src/config.py`

### 건축 요소 분류 기준

벽, 문, 창문, 계단, 가구, 치수, 텍스트, 기타 클래스를 정의하고, `WALL`, `MURO`, `PUERTAS`, `VENTANA` 등 다국어/도면 관행 기반 레이어 키워드를 baseline 규칙으로 사용합니다.

관련 코드: `ai/src/config.py`, `ai/src/classifier.py`

### 모델 학습 및 재학습 연동

현재 저장소에는 scikit-learn `RandomForestClassifier` 기반 학습 코드가 직접 포함되어 있습니다. HistGradientBoosting과 XGBoost는 관리자 재학습 UI에서 모델 선택값으로 제공되고, AI 서버의 `/api/mlops/train` 요청에 `model_type`, `max_iter`, `max_depth`, `learning_rate`, `train_ratio`, `val_ratio`를 전달하는 연동 코드로 확인됩니다.

관련 코드: `ai/src/classifier.py`, `frontend/components/admin/AIJobModal.tsx`, `backend/services/retrain_scheduler.py`

## 4. 핵심 기술적 문제와 해결

- DXF 도면마다 레이어 명명 규칙이 달라 분류 기준이 흔들리는 문제:
  레이어명 키워드 baseline과 ML 분류기를 함께 두어, 모델 파일이 없을 때도 규칙 기반 분류가 가능하도록 구성했습니다.

- AI 학습 기능이 별도 서버에서 실행되는 구조:
  프론트 관리자 UI와 백엔드 프록시/스케줄러를 통해 데이터셋 선택, 학습 요청, 로그 조회, 수동 재학습 트리거를 연결했습니다.

- 3D 모델 생성과 지도 배치 흐름의 연결:
  분류 결과 중 벽체 클래스를 GLB 생성 대상으로 삼고, 백엔드 모델 URL을 프론트 Cesium 뷰어에서 배치할 수 있도록 연결했습니다.

## 5. 전체 서비스 흐름

```mermaid
flowchart LR
  A["DXF 업로드"] --> B["DXF 엔티티 분석"]
  B --> C["레이어 및 건축 요소 분류"]
  C --> D["Footprint 또는 3D Mass 생성"]
  D --> E["백엔드 검증"]
  E --> F["Cesium 기반 3D 시각화"]
  F --> G["배치 결과 확인"]
```

## 6. 시스템 아키텍처

```mermaid
flowchart TB
  subgraph Frontend["Frontend: Next.js + Cesium"]
    UI["업로드/배치 UI"]
    Admin["관리자 AI 재학습 화면"]
    Viewer["Cesium 3D Viewer"]
  end

  subgraph Backend["Backend: FastAPI"]
    API["DXF/모델/검증 API"]
    Parser["DXF Parser"]
    Mass["3D Mass Generator"]
    Scheduler["Retrain Scheduler"]
  end

  subgraph AI["AI/DXF Module"]
    Extract["Feature Extractor"]
    Classifier["Layer Classifier"]
    Exporter["GLB Exporter"]
  end

  UI --> API
  API --> Parser
  Parser --> Extract
  Extract --> Classifier
  Classifier --> Exporter
  Exporter --> Mass
  Mass --> Viewer
  Admin --> Scheduler
  Scheduler --> Classifier
```

### 개인 담당 범위

```mermaid
flowchart LR
  A["DXF 특징 분석"] --> B["레이어/엔티티 속성 추출"]
  B --> C["분류 기준 정의"]
  C --> D["모델 선택 및 하이퍼파라미터 전달"]
  D --> E["학습 요청 연동"]
  E --> F["평가/로그 확인 화면 연동"]
```

## 7. 주요 기능

- DXF 업로드 및 엔티티 파싱
- 레이어 기반 건축 요소 분류
- 벽체/도면 정보 기반 3D 매스 생성
- Cesium 지도 기반 건물 배치 및 시각화
- 건폐율, 이격거리, 높이 제한 등 규정 검토
- 관리자 콘솔을 통한 프로젝트, 사용자, AI 모델, 규정 관리
- AI 서버 연동형 데이터셋 처리와 재학습 요청

## 8. 기술 스택

- Frontend: Next.js 15, React, TypeScript, Tailwind CSS, Zustand
- 3D/GIS: CesiumJS, Turf.js, V-World 연동 구조
- Backend: FastAPI, SQLAlchemy, SQLite/PostgreSQL
- CAD/Geometry: ezdxf, Shapely, PyProj, Trimesh, pygltflib
- AI/ML: scikit-learn, RandomForest, AI 서버 학습 연동
- Infra: Docker Compose, 환경변수 기반 설정

## 9. 프로젝트 구조

```text
ai/        DXF 특성 추출, 레이어 분류, GLB export 파이프라인 코드
backend/   FastAPI API, DB 모델, 규정 검토, 3D 모델 생성, 관리자 API
frontend/  Next.js UI, Cesium 뷰어, 관리자 콘솔, 배치/분석 화면
docs/      공개 가능한 기술 문서와 개인 기여 근거
```

## 10. 실행 방법

### Backend

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

### Frontend

```bash
cd frontend
npm ci
npm run dev
```

기본 접속 주소는 `http://localhost:3000`입니다.

### AI 모듈

```bash
cd ai
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m src.pipeline --batch
```

공개 저장소에는 재배포 권한이 확인되지 않은 DXF 샘플을 포함하지 않으므로, 로컬에서 보유한 테스트 DXF를 `ai/data/raw/` 또는 업로드 API에 직접 제공해야 합니다.

## 11. 환경변수 설정

```bash
cp .env.example .env
cp backend/.env.example backend/.env
cp frontend/.env.local.example frontend/.env.local
```

실제 API 키, DB URL, 토큰, 관리자 비밀번호는 로컬 `.env` 파일 또는 배포 환경의 Secret Manager에만 설정합니다. 예제 파일에는 플레이스홀더만 남겨 두었습니다.

## 12. 검증 및 테스트 결과

- Python 문법 검사: `PYTHONPYCACHEPREFIX=/private/tmp/team_gunchi_pycache python3 -m compileall -q backend ai`
- Frontend 의존성 설치 및 lint/build는 공개 전 검증 단계에서 실행 결과를 기록합니다.
- Staged 파일 대상 secret scan을 수행하고, 실제 키/비밀번호/DB URL/SSH private key가 없는지 확인합니다.
- 50MB 이상 추적 파일과 100MB 이상 추적 파일을 확인합니다.

## 13. 팀 구성과 역할 구분

현재 보존된 문서와 사용자 제공 정보에서 확인된 팀원은 다음과 같습니다.

- 김상현
- 서민혁
- 이호민

문서상 명시된 역할 구분:

- `docs/AI_INTERFACE.md`: Frontend/Backend API 호출과 UI, 데이터 전달, 이미지 LLM 연결은 호민 담당으로 기록됨
- AI Server 모델 개발/학습, 서버 탑재, API 엔드포인트 구현은 팀원 구현 범위로 기록됨
- 본 README의 개인 기여 항목은 서민혁 담당 범위로 정리한 내용이며, 팀 전체 기능을 단독 개발로 표현하지 않습니다.

## 14. 원본 프로젝트 및 출처

- 원본 팀 프로젝트: 가천대학교 종합설계 팀 프로젝트
- 원본 팀 저장소 URL: 현재 보존된 문서와 GitHub 원격 정보에서 별도 공개 URL을 확인하지 못했습니다. 확인되지 않은 주소는 추측해 적지 않았습니다.
- 공개 포트폴리오 저장소: `https://github.com/cbssmh/AI-3D-Architecture-Simulation-Portfolio`
- 원본 커밋 이력: 이 포트폴리오 저장소에는 보존되어 있지 않습니다.

자세한 출처와 사용 범위는 `NOTICE.md`를 참고하세요.

## 15. 라이선스·사용 범위 안내

정식 `LICENSE` 파일은 확인되지 않았습니다. 따라서 이 저장소에 임의의 오픈소스 라이선스를 추가하지 않았습니다.

본 저장소는 개인 포트폴리오 열람을 목적으로 공개되었습니다. 프로젝트 전체의 재사용 및 재배포 조건은 원본 프로젝트 기여자와의 협의가 필요합니다.
