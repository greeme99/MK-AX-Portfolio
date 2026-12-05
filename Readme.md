# AX 과제 허브 (MK-AX-Portfolio)

**`ax-gallery4.2.html` (Version 4.2)** 기준으로 정리한 전사 AX(AI Transformation) 과제 실행 허브 및 포트폴리오 갤러리입니다.  
Notion DB의 최신 카드 이미지와 과제 목록을 기반으로, 부서·카테고리별 AX/DX 과제와 실행 가능한 웹 앱을 한 화면에서 탐색하고 실행할 수 있습니다.

---

## 주요 기능

- **카테고리 필터링**: `전체`, `업무자동화`, `기간 시스템`, `표준화 (DX)`, `기타` 탭 전환
- **실시간 검색 및 부서 필터**: 과제명, 부서/기능, 설명, 태그 키워드 검색 및 부서/기능 드롭다운 필터
- **실시간 KPI 요약**: 등록 과제 수(32개), 부서/기능 수, 기간 시스템 수(8개), 실행가능 앱 수(31개) 자동 집계
- **카드 기반 실행 UI**: 썸네일 이미지(`assets/thumbs/notion-01.png` ~ `notion-32.png` / Fallback 카드), 진행 상태(`완료` / `시작 전`), 태그, 원클릭 `앱 실행` 버튼 제공
- **Notion DB 연동**: 상단 `Notion DB` 버튼을 통해 원본 Notion 데이터베이스 바로가기 지원
- **반응형 그리드**: 데스크톱(4열)부터 태블릿(3열/2열), 모바일(1열)까지 자동 대응
- **무의존성 단일 파일 구조**: 별도 빌드 과정 없이 순수 HTML/CSS/JavaScript로 동작

---

## 프로젝트 구조

```text
MK-AX-Portfolio/
├── ax-gallery4.2.html     # 메인 기준 갤러리 페이지 (Version 4.2)
├── index.html             # 기본 인덱스 페이지
├── assets/
│   └── thumbs/            # 과제 카드 썸네일 이미지 (notion-01.png ~ notion-32.png 등)
├── push-to-github.sh      # GitHub 푸시 스크립트
├── push.command           # macOS 실행용 푸시 커맨드
└── Readme.md              # 프로젝트 문서
```

---

## 등록 과제 목록 (총 32개)

### 1. 업무자동화 (15개)

| 부서/기능 | 과제명 | 상태 | 링크 |
| :--- | :--- | :---: | :--- |
| 제조기술 | 동작분석&라인 밸런스 시스템 | 완료 | [앱 실행](https://greeme99.github.io/mkj/vlm-prism) |
| 제조 | 생산실적 관리 | 시작 전 | [앱 실행](https://script.google.com/macros/s/AKfycbwTMeglYbwUCq1QwoeBsXc3F6MF5Pzxvc8zcu62ARUpIUit4H-jE2gXEaHCDXyGDbc9/exec) |
| 물류/자재관리 | 재고관리 시스템 | 완료 | [앱 실행](https://greeme99.github.io/mkj/swm.html) |
| 제조기술 | AOI-PCBA | 시작 전 | [앱 실행](https://greeme99.github.io/AOI-Vision-Inspection/) |
| 연구/개발 | PCB 원판 수율 최적 시뮬레이션 | 완료 | [앱 실행](https://greeme99.github.io/PCB-Yield-Visualizer/) |
| 품질 | 공정능력지수 산출 | 완료 | [앱 실행](https://greeme99.github.io/mkj/pca) |
| 기획 | 기업 경쟁력 분석 | 완료 | [앱 실행](https://greeme99.github.io/CCA/) |
| 구매 | 비철금속 시세 분석 | 완료 | [앱 실행](https://script.google.com/macros/s/AKfycbzARjJO5Pma7rbJa30HDzsw3ibusLN1goopON5fQ0YOn7oPMukojl9jsFYCv5s230HCDw/exec) |
| 제조기술 | AOI-Vision Inspection | 시작 전 | [앱 실행](https://greeme99.github.io/AOI-Vision-Inspection/) |
| 품질 | 실험계획법(DOE) 마스터 | 완료 | [앱 실행](https://greeme99.github.io/easyDOE/) |
| 영업 | 판매현황 Dashboard | 완료 | [앱 실행](https://greeme99.github.io/mkj/sales_dashboard) |
| 제조 | 제조설비 & Spareparts 관리 포탈 | 시작 전 | [앱 실행](https://greeme99.github.io/mkj/equipment_spareparts_webapp.html) |
| 인사 | HR Chatbot | 시작 전 | [앱 실행](https://greeme99-hr-chatbot-srchr-chatbotapp-91wgjl.streamlit.app/) |
| 연구/개발 | 기술특허 관리 | 시작 전 | [앱 실행](https://ax-patent-manage.vercel.app/) |
| 영업 | 수요예측 분석 | 시작 전 | [앱 실행](https://ax-scm.streamlit.app/demand_forecast) |

### 2. 기간 시스템 (8개)

| 부서/기능 | 과제명 | 상태 | 링크 |
| :--- | :--- | :---: | :--- |
| R&D(PLM) | R&D Portal | 완료 | [앱 실행](https://greeme99.github.io/AX-PLM/) |
| MES | 제조 종합 Portal | 완료 | [앱 실행](https://ax-mes.vercel.app) |
| SCM | SCM Portal | 완료 | [앱 실행](https://ax-scm.streamlit.app/) |
| WMS | WMS | 시작 전 | 링크 준비 중 |
| LLM-TCO-Simulator | LLM-TCO-Simulator | 시작 전 | [앱 실행](https://greeme99.github.io/LLM-TCO-Simulator/) |
| AX-Platform | AX Control Tower Dashboard | 완료 | [앱 실행](https://greeme99.github.io/mkj/ax_platform/#) |
| ERP | Standard ERP | 완료 | [앱 실행](https://greeme99.github.io/ERP-Portal/) |
| EIS | Executive Information System | 시작 전 | [앱 실행](https://greeme99.github.io/AX-EIS/eis_prototype_v3.html) |

### 3. 표준화 (DX) (2개)

| 부서/기능 | 과제명 | 상태 | 링크 |
| :--- | :--- | :---: | :--- |
| 제조-설비&부품 표준화 | 제조설비&Spareparts 관리 표준화 | 시작 전 | [앱 실행](https://greeme99.github.io/mkj/equipment_spareparts.html) |
| HR 표준화 | HR 업무 표준화 | 시작 전 | [앱 실행](https://greeme99.github.io/mkj/hr_dx.html) |

### 4. 기타 (7개)

| 부서/기능 | 과제명 | 상태 | 링크 |
| :--- | :--- | :---: | :--- |
| 여행 Planner | 여행 Planner | 시작 전 | [앱 실행](https://osakaguide-zbnymgsy.manus.space) |
| 사주&운세 | 사주&운세 | 시작 전 | [앱 실행](https://fortunetell-ajmjathc.manus.space) |
| 코칭 Tool | 인생 수레바퀴 | 완료 | [앱 실행](https://greeme99.github.io/mkj/life-wheel) |
| 나만의 컬러 (PCA) | Personal Color Analysis | 완료 | [앱 실행](https://personal-color-one.vercel.app/) |
| 여행 블로그 | 여행 블로그 | 시작 전 | [앱 실행](https://greeme99.github.io/CA-Travel/landing.html) |
| 골프 스윙 트레이너 | 골프 스윙 트레이너 | 시작 전 | [앱 실행](https://greeme99.github.io/Golf-Trainer/) |
| 논문마스터 | 논문 101 (주제 선정 ~ 작성 ~ 발표) 종합 가이드 | 완료 | [앱 실행](https://thesis-guide-app.fly.dev) |

---

## 실행 방법

1. 저장소를 클론한 뒤 `ax-gallery4.2.html` 파일을 브라우저로 직접 열거나 로컬 정적 서버로 실행합니다.
   ```bash
   python -m http.server 8000
   ```
2. 브라우저에서 `http://localhost:8000/ax-gallery4.2.html`에 접속합니다.

---

## 과제 추가 및 수정 방법

`ax-gallery4.2.html` 내 `<script>` 블록의 `tasks` 배열에 아래 형식의 객체를 추가하거나 수정합니다.

```javascript
{
  cat: '업무자동화', // '업무자동화' | '기간 시스템' | '표준화 (DX)' | '기타'
  dept: '부서/기능명',
  title: '과제명',
  status: '완료', // '완료' | '시작 전'
  url: 'https://...', // 빈 문자열('')일 경우 '링크 준비 중'으로 비활성화
  img: 'assets/thumbs/notion-XX.png',
  icon: 'AX',
  tags: ['태그1', '태그2', '태그3'],
  desc: '과제에 대한 간략한 설명'
}
```
