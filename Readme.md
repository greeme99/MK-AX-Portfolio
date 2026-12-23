# MK AX Portfolio (v1.1)

MK’s AX 컨설팅 3.0의 **AX 과제 Portfolio**를 한 화면에서 보고 바로 실행할 수 있게 만든 갤러리입니다.
부서·카테고리별 AX 과제 32건을 카드로 보여 주고, 카드의 `앱 실행` 버튼으로 각 웹 앱을 엽니다.

- **운영 주소:** https://greeme99.github.io/MK-AX-Portfolio/
- **기준 파일:** `MK-AX-Portfolio_v1.1.html` (`index.html`이 이 파일로 이동)
- **원본 데이터:** Notion `MK’s AX 컨설팅 3.0 / AX 과제 Portfolio` 데이터베이스

---

## 주요 기능

- **카테고리 탭:** `전체`, `업무자동화`, `기간 시스템`, `기타`
- **검색:** 과제명, 부서, 설명, 태그, 상태 키워드로 실시간 검색
- **부서 필터:** 10개 부서(개발/총무/환경안전, 구매, 기획, 물류/자재관리, 연구개발, 영업, 인사(HR), 제조, 제조기술, 품질) 드롭다운. 부서를 고르면 업무자동화 과제 기준으로 걸러집니다.
- **KPI 요약:** 등록 과제 수, 부서 수, 기간 시스템 수, 실행가능 앱 수를 자동 집계
- **과제 카드:** 썸네일, 부서, 진행 상태(`완료` / `진행 중`), 설명, 태그, `앱 실행` 버튼(새 탭)
- **반응형 레이아웃:** 데스크톱부터 모바일까지 자동 대응
- **단일 파일 구조:** 빌드 과정 없이 순수 HTML/CSS/JavaScript로 동작

---

## 배포

`main` 브랜치에 푸시하면 GitHub Pages(`pages build and deployment`)가 자동으로 배포합니다. 별도 빌드나 CI는 없습니다.

## 로컬 실행

```bash
git clone https://github.com/greeme99/MK-AX-Portfolio.git
cd MK-AX-Portfolio
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000/ 접속
```

---

## 프로젝트 구조

```text
MK-AX-Portfolio/
├── index.html                  # MK-AX-Portfolio_v1.1.html로 이동
├── MK-AX-Portfolio_v1.1.html   # 현재 운영 갤러리 (과제 데이터 포함)
├── assets/
│   └── thumbs/
│       ├── v1/                 # v1.x 카드 썸네일 (v1-XX.png, 과제명 png)
│       └── *.png               # 이전 버전 썸네일
├── MK-AX-Portfolio_v1.0.html   # 이전 버전
├── ax-gallery*.html            # 이전 버전 갤러리 (v1 ~ v4.2)
├── push-to-github.sh           # 로컬 푸시 스크립트 (AX-Demo 저장소용 예전 스크립트)
├── push.command                # macOS 실행용 푸시 커맨드
└── Readme.md
```

---

## 등록 과제 목록 (총 32건: 완료 18, 진행 중 14)


### 1. 업무자동화 (16건)

| 부서/기능 | 과제명 | 상태 | 링크 |
| :--- | :--- | :---: | :--- |
| 연구개발 | 연구개발 특허 조회 및 침해/소송 리스크 예방 시뮬레이션 시스템 | 진행 중 | [앱 실행](https://ax-patent-manage.vercel.app/) |
| 연구/개발 | PCB 원판 수율 최적 시뮬레이션 | 완료 | [앱 실행](https://greeme99.github.io/PCB-Yield-Visualizer/) |
| 제조기술 | AOI-PCBA | 진행 중 | [앱 실행](https://aoi-pcba-intelligence.onrender.com) |
| 제조기술 | AOI-Vision Inspection | 진행 중 | [앱 실행](https://greeme99.github.io/AOI-Vision-Inspection/) |
| 제조기술 | 동작분석&라인 밸런스 시스템 | 완료 | [앱 실행](https://greeme99.github.io/mkj/vlm-prism) |
| 제조 | 제조설비 & Spareparts 관리 포탈 | 진행 중 | [앱 실행](https://greeme99.github.io/mkj/equipment_spareparts_webapp.html) |
| 품질 | 통계분석 및 품질개선 종합 플랫폼 | 완료 | [앱 실행](https://statpro-mkax.vercel.app/) |
| 품질 | 실험계획법(DOE) 마스터 | 완료 | [앱 실행](https://easy-doe.vercel.app/) |
| 개발/총무/환경안전 | 2D/3D CAD Drawing to Cost Simulation | 진행 중 | [앱 실행](https://ax-cad.vercel.app/) |
| 구매 | 비철금속 시세 분석 | 완료 | [앱 실행](https://script.google.com/macros/s/AKfycbzARjJO5Pma7rbJa30HDzsw3ibusLN1goopON5fQ0YOn7oPMukojl9jsFYCv5s230HCDw/exec) |
| 물류/자재관리 | 재고관리 시스템 | 완료 | [앱 실행](https://greeme99.github.io/mkj/swm.html) |
| 영업 | 판매현황 Dashboard | 완료 | [앱 실행](https://greeme99.github.io/mkj/sales_dashboard) |
| 기획 | 기업 경쟁력 분석 | 완료 | [앱 실행](https://greeme99.github.io/CCA/) |
| 인사(HRDP) | 인사(HRDP) 직무체계 설계 | 완료 | [앱 실행](https://job-spec-analysis.vercel.app/) |
| HR 표준화 | HR 업무 표준화 | 완료 | [앱 실행](https://greeme99.github.io/mkj/hr_dx.html) |
| 제조-설비&부품 표준화 | 제조설비&Spareparts 관리 표준화 | 완료 | [앱 실행](https://greeme99.github.io/mkj/equipment_spareparts.html) |

### 2. 기간 시스템 (8건)

| 부서/기능 | 과제명 | 상태 | 링크 |
| :--- | :--- | :---: | :--- |
| EIS | Executive Information System | 진행 중 | [앱 실행](https://greeme99.github.io/AX-EIS/eis_prototype_v3.html) |
| ERP | Standard ERP | 진행 중 | [앱 실행](https://greeme99.github.io/ERP-Portal/) |
| MES | 제조 종합 Portal | 진행 중 | [앱 실행](https://ax-mes.vercel.app/) |
| AX-SCM | SCM Portal | 진행 중 | [앱 실행](https://greeme99.github.io/AX-SCM/) |
| PLM | 연구개발 시스템 (PLM : Product Lifecycle Management) | 진행 중 | [앱 실행](https://greeme99.github.io/AX-PLM/) |
| QMS | Quality Management System | 진행 중 | [앱 실행](https://greeme99.github.io/AX-QMS/) |
| FP&MRP | FP(Factory Planning) & MRP | 진행 중 | [앱 실행](https://greeme99.github.io/AX-FPnMRP/) |
| AX-Platform | AX Control Tower Dashboard | 진행 중 | [앱 실행](https://greeme99.github.io/mkj/ax_platform/#) |

### 3. 기타 (8건)

| 부서/기능 | 과제명 | 상태 | 링크 |
| :--- | :--- | :---: | :--- |
| 여행 블로그 | 캘리포니아 와인, 골프, 드라이브 여행 | 완료 | [앱 실행](https://joo.is/ca.travel) |
| 나만의 컬러 (PCA) | Personal Color Analysis | 완료 | [앱 실행](https://personal-color-one.vercel.app/) |
| On-Premise LLM-TCO-Simulator | On-Premise LLM-TCO-Simulator | 완료 | [앱 실행](https://greeme99.github.io/On-Premise_LLM-TCO-Simulator/) |
| Dream-Milestone (코칭 Toolkit) | 대학생-대학원생 대학 진로/진학 멘토링 코칭 프로그램 가이드 | 완료 | [앱 실행](https://sccdm.netlify.app/) |
| 삼코동 코칭 포털 | 코칭 동호회 코칭 포털(가이드, 참조자료, 코칭툴) | 완료 | [앱 실행](https://scc-coaching.vercel.app/) |
| 코칭 Tool 나눔터 | Coaching Techknowledge Sharing page | 완료 | [앱 실행](https://mkgreeme-web.github.io/CT-Sharing_Hub/) |
| 논문마스터 | 논문 101 (주제 선정 ~ 작성 ~ 발표) 종합 가이드 | 완료 | [앱 실행](https://thesis-guide-app.fly.dev/) |
| 골프 스윙 트레이너 | Golf Swing Trainer | 진행 중 | [앱 실행](https://greeme99.github.io/Golf-Trainer/) |

---

## 과제 추가·수정 방법

1. **Notion 먼저:** `MK’s AX 컨설팅 3.0 / AX 과제 Portfolio`에서 과제명, 부서, 상태, 과제 사례(앱 URL), 썸네일 이미지를 고칩니다.
2. **썸네일 저장:** 새 썸네일은 `assets/thumbs/v1/`에 1024×656 PNG로 넣습니다.
3. **갤러리 반영:** `MK-AX-Portfolio_v1.1.html`의 `<script>` 안 `tasks` 배열을 Notion과 같게 고칩니다.
4. **배포:** `main`에 푸시하면 GitHub Pages가 자동 배포합니다.

```javascript
{
  cat: '업무자동화',          // '업무자동화' | '기간 시스템' | '기타'
  dept: '품질',               // 카드에 보이는 부서/기능명
  deptGroup: '품질',          // 부서 필터용 그룹 (업무자동화 과제에 사용)
  title: '과제명',
  status: '완료',             // '완료' | '진행 중' | '시작 전'
  url: 'https://...',         // 빈 문자열('')이면 실행 버튼 비활성
  img: 'assets/thumbs/v1/v1-XX.png',
  icon: 'QA',                 // 카드 아이콘 2글자
  tags: ['태그1', '태그2', '태그3'],
  desc: '과제에 대한 한 줄 설명'
}
```

---

© MK 컨설팅 & 코칭
