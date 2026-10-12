<img src="assets/profile.png" width="120" align="right" alt="Sungeun">

# Sungeun

**회사에서 반복 업무를 AI 시스템으로 바꿔 직접 구축합니다.**

금솔커뮤니케이션에서 마케팅 실무를 하며, 매일 손으로 하던 확인·기록·보고 업무를 골라 사내 도구로 만들고 실제 업무에 운영하고 있습니다.
기획부터 배포까지 AI 에이전트 팀을 설계하고 지휘해서 만듭니다.

<br>

## 하는 일

| 단계 | 내용 |
|---|---|
| 문제 찾기 | 현업에서 시간이 가장 많이 드는 반복 업무를 고르고, 지금 걸리는 시간을 숫자로 잡습니다. |
| 설계·지휘 | 개발·디자인·QA 역할을 AI 에이전트(Claude Code)에 나눠 맡기고, 계획·검수·배포는 직접 합니다. |
| 운영 | 실제 업무에 배포하고, 쓰는 사람의 피드백으로 계속 고칩니다. |

<br>

## 프로젝트

<table>
<tr>
<td width="33%" valign="top">
<a href="projects/modoo-kumsol/README.md"><img src="assets/modoo/home.png" alt="모두의 금솔 화면"></a>
<h3>모두의 금솔</h3>
<p>사내 AX 공모전 플랫폼.<br>접수·AI 요약·심사·보관을 한곳에서.</p>
<p><b>전 직원 대상 운영</b><br>제출 1건마다 시트·드라이브 자동 보관</p>
<a href="projects/modoo-kumsol/README.md">자세히 보기 →</a>
</td>
<td width="33%" valign="top">
<a href="projects/clipdesk/README.md"><img src="assets/clipdesk/home.png" alt="클립데스크 화면"></a>
<h3>클립데스크</h3>
<p>숏폼 운영 모니터.<br>업체별 일정·성과·보고를 한 화면에서.</p>
<p><b>업체 22곳 · 콘텐츠 282건</b><br>시트 여러 장을 앱 하나로</p>
<a href="projects/clipdesk/README.md">자세히 보기 →</a>
</td>
<td width="33%" valign="top">
<a href="projects/search-monitor/README.md"><img src="assets/search-monitor/dashboard.png" alt="검색 노출 모니터링 키트 화면"></a>
<h3>병원 검색 노출 모니터링 키트</h3>
<p>네이버 검색 노출 순위를<br>매일 자동으로 검사합니다.</p>
<p><b>키워드 약 300개 매일 자동</b><br>검사 1회 3시간 25분 → 약 35분</p>
<a href="projects/search-monitor/README.md">자세히 보기 →</a>
</td>
</tr>
</table>

<br>

## 성과

| 숫자 | 내용 |
|---|---|
| **3개** | 직접 만들어 실제 업무에 운영 중인 사내 시스템 |
| **약 300개 / 일** | 사람이 검색해 기록하던 노출 확인 키워드를 매일 오전 10시 자동 검사 |
| **3시간 25분 → 약 35분** | 키워드 288개 검사 1회 소요 시간(동시 검사·간격 최적화) |
| **22곳 · 282건** | 숏폼 운영 업체와 콘텐츠를 시트 여러 장에서 앱 하나로 이관 |
| **메뉴 14개 → 4묶음** | 운영 화면 개편, 24개 화면 × 5개 폭에서 깨짐·겹침·넘침 0 |
| **0건** | 검색 수집에서 실제 IP 사용(프록시 검증 실패 시 검색 중단) |

<br>

## 기술

| 분야 | 사용 기술 |
|---|---|
| 화면 | React, TypeScript, Vinext(Next.js 호환), Tailwind CSS, shadcn/ui, HTML·CSS·JavaScript |
| 서버·데이터 | Cloudflare Workers · D1 · R2 · Pages, Supabase(Auth · Postgres · RLS), Vercel |
| 자동화·수집 | Node.js, Playwright, OCR, Google Apps Script(시트·드라이브·메일) |
| AI | Claude API(요약·평가), Claude Code(에이전트 팀 개발), 외부 AI 영상 생성 API 연동 |

<br>

## 일하는 방식

- **역할을 나눈 AI 팀** — PM이 계획·검수·배포를 맡고, 개발·디자인·QA는 역할별 에이전트 세션이 각자의 작업 폴더(git worktree)에서 동시에 진행합니다.
- **모듈 구조** — 기능은 독립 모듈로 만들어 넣고 빼기만으로 붙고 떨어지게 합니다. 여러 프로젝트가 쓰는 기능은 공용 모듈로 모아 재사용합니다.
- **보안 기본값** — 비밀값이 커밋되면 자동 차단, 커밋 안 된 변경이 있으면 배포 차단. 검색 수집은 프록시를 거치고 출구 IP를 검증한 뒤에만 실행합니다.
- **배포 전 측정** — 화면은 375·1024·1170·1280·1440px 다섯 폭에서 줄바꿈·겹침·가로 넘침을 자동 측정하고, 입력부터 결과 화면까지 실제로 눌러 본 뒤 배포합니다.

<br>

<sub>소개한 프로젝트의 코드와 데이터는 회사 업무용이라 비공개입니다. 화면 캡처의 업체명·키워드·담당자는 예시값으로 바꿨습니다.</sub>
