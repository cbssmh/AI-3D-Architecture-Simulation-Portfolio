# 서민혁 개인 기여 근거

이 문서는 현재 저장소에 남아 있는 코드, 주석, 문서, API 요청 구조를 기준으로 서민혁의 담당 또는 기여 범위를 정리합니다. 확인되지 않은 정확도, 성능 개선율, 원본 팀 저장소 URL은 작성하지 않습니다.

## 1. 담당 문제

DXF 도면은 작성자와 CAD 관행에 따라 레이어명과 엔티티 구성이 달라집니다. 이 프로젝트에서 서민혁의 담당 범위는 DXF 엔티티와 레이어 특성을 분석해 벽, 문, 창문 등 건축 요소 분류 흐름으로 연결하고, 관리자 화면에서 AI 학습/재학습 요청을 실행할 수 있도록 연동하는 문제로 정리됩니다.

## 2. 개인 담당 범위

- DXF 데이터와 레이어 특성 분석
- 벽, 문, 창문 등 건축 요소 분류 기준 정리
- RandomForest 기반 레이어 분류 baseline
- HistGradientBoosting, RandomForest, XGBoost 모델 선택 UI와 학습 요청 연동
- max_iter, max_depth, learning_rate 등 하이퍼파라미터 전달 UI
- 학습·검증 데이터 분할 비율 전달 UI
- 관리자 AI 재학습 기능과 학습 실행 구조 연동
- DXF 분석 -> AI 분류 -> 3D 모델 생성 -> Cesium 시각화 흐름 설계/연계

## 3. 구현 또는 연동 내용

### DXF 엔티티 특성 추출

- 주장: DXF에서 엔티티 타입, 레이어명, 좌표, 길이, 반경, 꼭지점 수 등 분류와 모델 생성에 필요한 속성을 추출한다.
- 근거 파일: `ai/src/extractor.py`
- 관련 함수 또는 컴포넌트: `FeatureExtractor.extract`, `FeatureExtractor._extract_entity`, `FeatureExtractor.get_layer_stats`
- 근거 수준: 직접 구현

### 건축 요소 분류 기준

- 주장: 벽, 문, 창문, 계단, 가구, 치수, 텍스트, 기타 클래스를 정의하고 레이어명 키워드 기반 baseline을 둔다.
- 근거 파일: `ai/src/config.py`
- 관련 함수 또는 컴포넌트: `LAYER_CLASSES`, `LAYER_PATTERNS`, `TARGET_ENTITY_TYPES`
- 근거 수준: 직접 구현

### RandomForest 학습 baseline

- 주장: 레이어명을 문자 n-gram TF-IDF로 벡터화하고 RandomForestClassifier로 학습/예측하는 구조가 있다.
- 근거 파일: `ai/src/classifier.py`
- 관련 함수 또는 컴포넌트: `MLClassifier.fit`, `MLClassifier.predict`, `MLClassifier.predict_proba`
- 근거 수준: 직접 구현

### DXF -> 분류 -> GLB 파이프라인

- 주장: DXF 추출, 레이어 분류, GLB 내보내기를 순차 실행하는 파이프라인이 있다.
- 근거 파일: `ai/src/pipeline.py`, `ai/src/exporter.py`
- 관련 함수 또는 컴포넌트: `AIPipeline.step_extract`, `AIPipeline.step_classify`, `AIPipeline.step_export`, `AIPipeline.run`, `GLBExporter.export_walls`
- 근거 수준: 직접 구현

### 모델 선택 및 하이퍼파라미터 연동

- 주장: 관리자 UI에서 HistGradientBoosting, RandomForest, XGBoost 모델 선택값과 max_iter, max_depth, learning_rate를 학습 요청 body에 포함한다.
- 근거 파일: `frontend/components/admin/AIJobModal.tsx`
- 관련 함수 또는 컴포넌트: `MODEL_TYPES`, `AIJobModal`, `submit`
- 근거 수준: 연동

### 학습·검증 데이터 분할 연동

- 주장: 관리자 UI에서 train_ratio와 val_ratio를 선택해 AI 서버 학습 요청에 전달한다.
- 근거 파일: `frontend/components/admin/AIJobModal.tsx`
- 관련 함수 또는 컴포넌트: `SPLIT_PRESETS`, `AIJobModal`, `submit`
- 근거 수준: 연동

### 관리자 수동 재학습 트리거

- 주장: 관리자 API가 재학습 스케줄러를 통해 수동 재학습을 실행할 수 있다.
- 근거 파일: `backend/api/admin_routes.py`, `backend/services/retrain_scheduler.py`
- 관련 함수 또는 컴포넌트: `trigger_manual_retrain`, `RetrainScheduler.manual_trigger`, `RetrainScheduler._trigger_retrain`
- 근거 수준: 연동

### AI 서버 프록시와 모델 상태 조회

- 주장: 백엔드가 AI 서버 URL을 환경변수 또는 관리자 설정에서 읽고, AI 서버 API를 프록시한다.
- 근거 파일: `backend/api/admin_routes.py`, `frontend/lib/api.ts`
- 관련 함수 또는 컴포넌트: `_ai_base_url`, `_ai_proxy_get`, `_ai_proxy_post`, `adminApi.listExperiments`, `adminApi.deployAIModel`
- 근거 수준: 연동

## 4. 기술적 의사결정

- 레이어명은 도면마다 다르므로 규칙 기반 baseline과 ML 분류기를 함께 둔다.
- 레이어명 텍스트는 짧고 표기 변형이 많기 때문에 문자 n-gram TF-IDF를 사용한다.
- AI 서버 학습은 관리자 UI에서 모델 타입과 하이퍼파라미터를 전달하는 방식으로 분리해, 프론트/백엔드가 학습 실행 구조와 느슨하게 결합되도록 한다.
- 공개 저장소에서는 권한이 확인되지 않은 DXF/GLB 샘플을 제외하고, 코드는 사용자가 로컬에서 보유한 DXF를 업로드해 실행하도록 둔다.

## 5. 입력과 출력

### 입력

- DXF 파일
- DXF 엔티티: LINE, CIRCLE, ARC, LWPOLYLINE, TEXT, MTEXT, INSERT, DIMENSION 등
- 레이어명과 엔티티별 좌표/길이/반경/꼭지점 정보
- 관리자 UI에서 전달하는 모델 타입, 하이퍼파라미터, 데이터 분할 비율

### 출력

- 엔티티 속성 DataFrame
- 레이어 통계 JSON
- `predicted_class`가 포함된 분류 결과
- 벽체 기반 GLB 생성 결과
- AI 서버 재학습 요청 및 로그/상태 조회 결과

## 6. 주요 어려움과 해결 방법

- 도면마다 레이어명이 달라 벽/문/창문을 고정 규칙만으로 구분하기 어려움:
  다국어/도면 관행 기반 키워드 baseline과 ML 분류 구조를 함께 구성

- AI 학습 코드가 별도 서버 또는 별도 실행 구조에 있을 수 있음:
  관리자 UI와 백엔드 스케줄러에서 학습 요청 파라미터를 명확히 전달하도록 연동

- DXF 분석 결과를 3D 시각화까지 연결해야 함:
  추출, 분류, GLB export, 백엔드 모델 URL, Cesium 뷰어 배치를 단계별로 연결

## 7. 검증 방법

- Python 문법 검사: `PYTHONPYCACHEPREFIX=/private/tmp/team_gunchi_pycache python3 -m compileall -q backend ai`
- Frontend lint/build: `npm ci`, `npm run lint`, `npm run build`
- Staged 파일 secret scan
- 50MB/100MB 이상 추적 파일 검사
- Git에 포함된 DXF/GLB/데이터셋 검사
- README 상대 링크 및 Mermaid 블록 검사

## 8. 코드 근거 요약

| 주장 | 근거 파일 | 관련 함수 또는 컴포넌트 | 근거 수준 |
|---|---|---|---|
| DXF 엔티티 속성 추출 | `ai/src/extractor.py` | `FeatureExtractor.extract`, `_extract_entity` | 직접 구현 |
| 레이어 통계 생성 | `ai/src/extractor.py` | `get_layer_stats` | 직접 구현 |
| 분류 클래스와 키워드 기준 정의 | `ai/src/config.py` | `LAYER_CLASSES`, `LAYER_PATTERNS` | 직접 구현 |
| RandomForest 학습 baseline | `ai/src/classifier.py` | `MLClassifier.fit` | 직접 구현 |
| DXF -> 분류 -> GLB 파이프라인 | `ai/src/pipeline.py`, `ai/src/exporter.py` | `AIPipeline.run`, `GLBExporter.export_walls` | 직접 구현 |
| HistGradientBoosting/RandomForest/XGBoost 선택 | `frontend/components/admin/AIJobModal.tsx` | `MODEL_TYPES`, `submit` | 연동 |
| max_iter/max_depth/learning_rate 전달 | `frontend/components/admin/AIJobModal.tsx` | `submit` | 연동 |
| train_ratio/val_ratio 전달 | `frontend/components/admin/AIJobModal.tsx` | `SPLIT_PRESETS`, `submit` | 연동 |
| 관리자 수동 재학습 | `backend/api/admin_routes.py`, `backend/services/retrain_scheduler.py` | `trigger_manual_retrain`, `_trigger_retrain` | 연동 |
| DXF 분석과 3D 생성 연계 | `backend/main.py`, `ai/src/pipeline.py` | `generate_mass`, `AIPipeline.run` | 설계·분석 |
