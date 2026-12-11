<div align="center">

<img src="docs/images/readme-banner.svg" alt="ReelMate - 브랜드 가이드와 내 편집 스타일로, 협찬 릴스 초안을 만듭니다" width="100%">

완성 릴스에서 <b>내 편집 스타일</b>을 저장하고, 협찬 촬영 원본을<br>
<b>브랜드 가이드</b>에 맞는 컷과 자막 초안으로 구성하는 Windows 로컬 편집 작업 공간

[![로컬 실행](https://img.shields.io/badge/로컬_실행-Windows-d0456a?style=for-the-badge)](docs/local-setup.md)
[![요구사항 상태표](https://img.shields.io/badge/요구사항_상태표-docs-555555?style=for-the-badge)](docs/requirements-status.md)

[🏆 핵심 성과](#results) · [🧩 핵심 기능](#features) · [🛠 기술 스택](#stack) · [🚦 검증 게이트](#gates) · [📦 입출력 범위](#scope) · [🚀 실행](#run)

</div>

<br>

<a name="results"></a>
<h2 align="center">🏆 핵심 성과</h2>

<p align="center">
  <img src="docs/images/readme-results.png" alt="핵심 성과: Python 테스트 25개 통과, 기능 요구사항 20개 추적, 3가지 화면 비율 출력, 5단계 편집 작업 흐름" width="100%">
</p>

<details>
<summary><b>측정 조건과 설명 보기</b></summary>

<br>

> 수치는 [요구사항 상태표](docs/requirements-status.md)에서 가져왔다. 초기 ZIP과 실제 촬영 자료가 없어 합성 영상·한글 자막·합성 음성으로 검증했다.

- **25개 Python 테스트 통과.** 분석 3 · CapCut 7 · 서비스 15개 테스트와 React 빌드, Streamlit AppTest, Edge 브라우저 E2E를 Windows에서 통과했다. 환경은 Python 3.12.10 · Node.js 24.22.0 · Streamlit 1.66.1 · FFmpeg/ffprobe 9.0.2 · Edge 157.
- **출력은 프레임 단위로 확인했다.** 합성 원본으로 10초 · 540×960 · 30fps · 컷 순서 · 오디오 · 한글 자막을 확인했고, WebM 원본으로 1:1·16:9 출력과 65프레임 길이를 확인했다. 같은 버전의 자막·컷시트·EDL·보고서가 함께 만들어지고 이전 버전이 보존되는 것도 확인했다.
- **모델 추정과 사람 확인을 나눈다.** CLIP 라벨은 후보로만 보여 주고, 필수 장면 검수에는 사람이 확인한 라벨과 타임코드만 쓴다. 화면·음성 조건은 직접 확인 근거를 기록한다.
- **영상은 밖으로 나가지 않는다.** CLIP·Whisper·OCR은 로컬에서 돌고, Gemini를 켰을 때도 가이드 본문·편집 메타데이터·요청 텍스트만 전송한다. API 키는 서버 환경변수나 `secrets.toml`로만 관리한다.
- **작업이 끊겨도 이어서 연다.** 브라우저 새로고침이나 서버 재시작 뒤에도 내 프로젝트에서 작업과 출력 이력을 다시 열 수 있다. 390px 화면에서 프로젝트 설정·자료 등록·편집안 검토의 가로 넘침도 검사했다.
- **한계:** 실제 릴스의 스타일 품질, 제품 장면 분류 품질, OCR 인식은 아직 평가하지 않았다. Gemini는 서버 키·모델을 설정하지 않아 실제 API 결과를 검증하지 못했고, 실패 응답에서 이전 데이터가 보존되는 것까지만 확인했다.

</details>

<br>

<a name="features"></a>
<h2 align="center">🧩 핵심 기능</h2>

<p align="center">
  <img src="docs/images/readme-features.png" alt="핵심 기능 6가지: 프로젝트·자료 등록, 장면 분석, 스타일 프로필, 편집안 검토·검수, 자막·AI 보조, 내보내기" width="100%">
</p>

<details>
<summary><b>기능별 상세 설명 보기</b></summary>

<br>

> 화면은 프로젝트 → 자료 → 분석 → 검토 → 내보내기 5단계로 진행한다. AI 기능은 모두 선택 사항이며, 없어도 수동으로 끝까지 편집할 수 있다.

#### 1. 프로젝트·자료 등록
- 브랜드, 제품, 목표 길이, 화면 비율을 설정하고, 승인된 스타일이 있으면 바로 고른다.
- 촬영 원본, 완성 레퍼런스, PDF·TXT 가이드를 따로 등록한다. 텍스트 가이드는 직접 입력할 수 있다.
- 가이드 원문을 대조해 브랜드 규칙을 저장하고 승인한다.

#### 2. 장면 분석
- CLIP이 촬영 원본의 실제 프레임을 장면 후보로 분류하고, 시간 범위·유사도·사용 모델을 함께 기록한다. 인접한 같은 라벨은 하나로 묶는다.
- 필요한 장면 구간을 좁힌 뒤 라벨을 확인하거나 후보를 제외한다.
- 완성 레퍼런스를 1편 이상 등록하면 FFmpeg로 컷 전환 후보와 평균 컷 길이를 측정한다.

#### 3. 스타일 프로필
- 레퍼런스의 컷 길이와 함께 첫 제품 노출, 자막 특성을 CLIP·OCR로 추정하거나 직접 기록한다.
- 승인한 스타일 프로필은 다른 프로젝트에서 선택할 수 있고, JSON으로 저장·가져올 수 있다.

#### 4. 편집안 검토·검수
- 컷을 직접 추가하거나 수동 초안으로 시작해 컷 순서, 원본 시간, 자막 문구·시간·위치를 고친다.
- 컷 잠금과 같은 길이의 선택 컷 교체, 선택 컷만 다시 편집하는 기능을 지원한다.
- 검수 결과는 충족 · 미충족 · 직접 확인 필요로 나눈다.

#### 5. 자막·AI 보조
- **Whisper**: 오디오가 있는 원본을 전사하고, `Whisper 자막 가져오기`로 사용 중인 컷의 타임라인 시간으로 바꿔 기존 자막과 겹치지 않게 추가한다.
- **OCR**: Tesseract(`kor`·`eng`)로 레퍼런스 표본 프레임의 글자 영역을 기록한다.
- **Gemini**: 가이드 규칙 구조화, 스타일 요약, 편집안 생성, 선택 컷 재편집에 쓴다. 허용되지 않은 후보나 실패 응답이 오면 이전 데이터를 그대로 둔다.

#### 6. 내보내기
- 저장된 버전으로 MP4를 만들고, 개별 컷 MP4와 SRT를 담은 대체 ZIP에 컷시트 CSV · EDL JSON · 검수 JSON을 함께 넣는다.
- CapCut 편집 프로젝트 ZIP은 Windows CapCut 9.x 시험용 초안에 컷과 텍스트를 독립 트랙으로 구성한다. 실제 앱에서의 편집·저장·재열기는 검증 대기다. → [CapCut 초안 준비 및 적용](docs/capcut-validation.md)

</details>

<br>

<a name="stack"></a>
<h2 align="center">🛠 기술 스택</h2>

<p align="center">
  <img src="docs/images/readme-stack.png" alt="기술 스택: React 19, Streamlit 1.66, FFmpeg, CLIP, faster-whisper, Tesseract OCR, Gemini API, pytest, Playwright 및 요청 흐름" width="100%">
</p>

<details>
<summary><b>모듈 구성 보기</b></summary>

<br>

| 경로 | 역할 |
|---|---|
| `streamlit_reelmate.py` | Streamlit 진입점. `frontend/dist/` React 빌드와 `frontend/streamlit.css`를 띄운다 |
| `frontend/src/` | React 화면(프로젝트 · 자료 · 검토 · 스타일). `-Rebuild`로 esbuild 빌드 |
| `reelmate/service.py` | 프로젝트·스타일 프로필 저장과 화면 요청 처리 |
| `reelmate/media.py` | FFmpeg·ffprobe 실행, 메타데이터·썸네일, 컷 전환 탐지, 표본 프레임 추출 |
| `reelmate/analysis.py` | CLIP 장면 분류, 레퍼런스 스타일 측정, OCR, Whisper 전사, 가이드 읽기 |
| `reelmate/planner.py` · `validation.py` | 편집안 구성과 범위·ID·중복·길이·잠금·필수 규칙 검사 |
| `reelmate/renderer.py` · `exporter.py` | MP4 렌더링과 대체 ZIP·컷시트·EDL·검수 JSON 생성 |
| `reelmate/capcut*.py` | CapCut 9.x 시험용 초안 패키지와 적용 도구 |
| `reelmate/ai.py` | Gemini 규칙 구조화·편집안 생성 |
| `reelmate.ipynb` | 모델 부분(CLIP · Whisper · Gemini) 실험 노트북 → [노트북 코드 설명](reelmate_notebook_guide.md) |

</details>

<br>

<a name="gates"></a>
<h2 align="center">🚦 검증 게이트</h2>

<p align="center">
  <img src="docs/images/readme-gates.png" alt="WBS 검증 게이트: G1 CapCut 대기, G2 데이터 부분 통과, G3 수동 엔진 통과, G4 AI 부분 통과, G5 화면 통합 통과, 남은 검증 항목" width="100%">
</p>

<p align="center">기능 요구사항(FR)과 비기능 요구사항(NFR)별 근거는 <a href="docs/requirements-status.md"><b>요구사항 상태표</b></a>에 정리했습니다.</p>

<br>

<a name="scope"></a>
<h2 align="center">📦 입출력 범위</h2>

<div align="center">

| 항목 | 지원 범위 |
|---|---|
| 영상 | MP4·MOV·M4V·WebM, 개당 20MB·120초, 한 번에 최대 6개, 프로젝트 합계 100MB |
| 가이드 | PDF 또는 UTF-8/CP949 TXT, 최대 5MB, PDF 80페이지, 본문 50,000자. 스캔 PDF는 텍스트 입력 사용 |
| 편집안 | 목표 1~60초, 컷 최소 0.1초, 최대 컷 120개·자막 120개·규칙 100개 |
| 출력 | 30fps H.264/AAC MP4. 9:16 540×960, 16:9 960×540, 1:1 720×720. 편집 ZIP 최대 80MB |
| CapCut 시험용 프로젝트 | 자막을 합성하지 않은 전체 길이의 정규화 소스, 컷·독립 텍스트 타임라인. ZIP 최대 80MB |

</div>

<br>

<a name="run"></a>
<h2 align="center">🚀 실행</h2>

<p align="center"><code>.venv</code>가 준비된 Windows에서는 한 줄로 시작하고, 브라우저에서 <code>http://127.0.0.1:8501</code>을 엽니다.</p>

```powershell
Set-Location C:\reelmate
.\start_windows.cmd
```

<details>
<summary><b>설치 · 선택 기능 · 배포 · 테스트 보기</b></summary>

<br>

| 상황 | 명령 · 문서 |
|---|---|
| 새 환경 설치 | `powershell -NoProfile -ExecutionPolicy Bypass -File .\setup_windows.ps1` (React를 다시 빌드할 때 `-Rebuild`) |
| CLIP·Gemini·Whisper 포함 설치 | `powershell -NoProfile -ExecutionPolicy Bypass -File .\setup_windows.ps1 -AI -Whisper` |
| Gemini 설정 | 환경변수 또는 `.streamlit/secrets.toml`에 `GEMINI_API_KEY`, `GEMINI_MODEL` (변수명은 `.env.example`) |
| 테스트 | `.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt` 후 `.\.venv\Scripts\python.exe -m pytest -q` |
| Streamlit Community Cloud | Main file path `streamlit_reelmate.py`, Python `3.12`. `packages.txt`로 FFmpeg·한글 글꼴·OCR 데이터 설치 |

- `start_windows.cmd`는 개인용 모드로 `127.0.0.1`에 바인딩하고 `data`에 저장한다. 저장 경로는 `REELMATE_DATA_DIR`로 바꿀 수 있다.
- 프로젝트를 삭제하면 등록 자료, 편집안, 출력과 이력을 함께 지우고, 별도로 저장한 스타일 프로필은 남긴다.
- 자세한 설치 옵션, 환경변수, 클라우드 배포, 브라우저 테스트는 → [로컬 실행 · 배포 · 테스트 문서](docs/local-setup.md)

</details>
