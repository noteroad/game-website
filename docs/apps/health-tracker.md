# 건강 기록장 — health-tracker

## 배포 및 경로
- 앱 식별자: `health-tracker`
- 실험실 목록: `lab/index.html`
- 실제 실행 파일: `lab/health-tracker/index.html`
- 파일 다운로드: 실험실과 앱 설정에서 동일한 `index.html`을 `건강_기록장.html`로 내려받음
- 앱 셸: `manifest.webmanifest`, `icon.svg`, `sw.js`
- 공개 주소: https://dundungames.com/lab/health-tracker/
- 배포 경로: GitHub `noteroad/game-website` main → 기존 Cloudflare 자동 배포
- 기존 `worker.js`, `wrangler.jsonc`, `functions/api/weather.js`는 변경하지 않음

## 기능
- 혈당과 인슐린 함께 또는 단독 기록, 공복 지정, 사용자 기준에 따른 참고 인슐린 계산
- 키·체중·BMI, 성인·소아의 연령·성별 참고 구간, 혈압·심박수 상태 태그 및 설명
- 날짜별 기록, 전체 기록 필터, 기간별 추세, 카드 내 수정·삭제·불러오기, 시간 수정
- 시작 탭, 숫자 조절, 다크 모드 등 사용자 설정
- 로컬 자동 저장, JSON 백업·복원, CSV 내보내기, HTML 단일 파일 다운로드
- 서비스 워커가 공개 정적 앱 셸만 저장함. 건강 측정값은 캐시에 저장하지 않음

## 데이터 및 보안 주의
- 기록은 브라우저 `localStorage`에만 저장되므로 자동 동기화·클라우드 백업이 되지 않음.
- 동일 출처의 다른 자바스크립트가 같은 `localStorage`에 접근할 수 있음. 공개 사이트의 코드 보안과 사용자 브라우저 보안에 주의.
- 다운로드 HTML(`file://`)과 HTTPS 주소는 기록 저장 공간이 다름. 기록 이동은 JSON 백업·복원 이용.
- 서비스 워커 캐시가 있더라도 앱 업데이트와 기기 손상에 대비해 JSON 백업을 별도 보관.
- 사용자 지정 인슐린 증감 계산은 진료 지침 또는 처방을 대체하지 않음. 실제 투여량을 확인하고 기록.

## 검증 (2026-11-26)
- [x] 저장소 `README.md`와 실험실 `lab/index.html`, 잔돈 교환기 PWA 구조 검토
- [x] 단일 HTML의 기본 저장·편집 기능 유지 및 의존성 검토
- [x] 실험실 목록에서 앱 및 HTML 다운로드 링크 등록
- [x] 앱에서 HTML 다운로드와 서비스 워커 등록 코드 추가
- [x] 기존 Worker 및 기상청 API 파일 변경 없음
- [ ] 공개 HTTPS 주소의 실제 응답, Cloudflare 자동 배포 상태 확인
- [ ] 실제 휴대폰에서 기록 지속·오프라인 진입·백업 복원 종단 간 확인
- 저장소에는 `AGENTS.md`와 기존 `docs/apps/`가 없었으며, 현재 프로젝트 지침에 맞춰 새 문서 디렉터리를 추가함

## 변경 기록
- 2026-11-26: 건강 기록장을 실험실 정적 앱으로 통합하고 목록 등록, HTML 다운로드, PWA 셸, 앱 문서 및 README 작성.

## 남은 작업
- Cloudflare 공개 배포 결과 확인 및 모바일에서 신규 설치 후 기록·복원 검증
