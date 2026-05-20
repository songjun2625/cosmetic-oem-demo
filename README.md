# Cosmetic OEM/ODM Platform — MVP Demo

화장품 OEM/ODM 사를 위한 통합 플랫폼 MVP. 단일 HTML 데모.

## 라이브 데모
👉 https://songjun2625.github.io/cosmetic-oem-demo/

## 3개 모듈
1. **원료 관리 ERP** — 엑셀 임포트/익스포트, 검색·필터, CRUD, 상태·EWG 등급 색상
2. **단가 계산기** — BOM 작성 → 자재·임가공·포장·마진·VAT 자동 계산
3. **고객 개발 요청** — 컨셉 입력 → 카테고리별 자동 견적 미리보기 + 관리자 인박스

## 기술
- 단일 HTML, no build step
- SheetJS (xlsx) · Tailwind CDN · Pretendard
- 데이터는 localStorage 저장 (브라우저 단일 세션)

## 본 제품
이 MVP는 데모용입니다. 본 제품은 Electron + better-sqlite3 기반 데스크탑 ERP로 별도 진행 중.
