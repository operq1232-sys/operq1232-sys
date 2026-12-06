<img src="assets/profile.png" width="120" align="right" alt="Sungeun">

# Sungeun (송성은)

**AX 추진 · AI 전환 기획/PM — 현업의 반복 업무를 AI 체계로 옮겨 팀이 매일 쓰게 만듭니다.**

병원 마케팅 대행사 금솔커뮤니케이션의 마케팅 팀장입니다. 매일 손으로 하던 확인·기록·보고 업무를 골라 사내 도구로 바꾸고 실제 업무에 운영합니다.
개발·디자인·QA는 AI 코딩 에이전트(Claude Code)에 나눠 맡기고, 요구사항 정의·검수·배포는 제가 합니다.

포트폴리오(케이스 스터디·이력서 PDF): **https://portfolio.freescout.co.kr**

<br>

## 하는 일

| 단계 | 내용 |
|---|---|
| 문제 찾기 | 현업에서 시간이 가장 많이 드는 반복 업무를 고르고, 지금 걸리는 시간을 숫자로 잡습니다. |
| 배정·검수 | 개발·디자인·QA 역할을 AI 코딩 에이전트에 나눠 맡기고, 요구사항·검수·배포는 직접 합니다. |
| 운영 | 실제 업무에 배포하고, 쓰는 사람의 피드백으로 계속 고칩니다. |

이렇게 직접 만들기 시작한 계기는 실패한 프로젝트입니다. 외부 공동 개발로 추진한 바이럴 마케팅 ERP(AG Office)는 AI 기술이 발전하는 속도를 개발 속도가 따라가지 못해 실패했고, 그 뒤로 필요한 도구를 AI 코딩 에이전트로 직접 만듭니다. ([케이스 3](https://portfolio.freescout.co.kr/work/ag-office))

<br>

## 프로젝트

<table>
<tr>
<td width="33%" valign="top">
<a href="projects/modoo-kumsol/README.md"><img src="assets/modoo/home-blur.webp" alt="모두의 금솔 화면(글자를 흐리게 처리)"></a>
<h3>모두의 금솔</h3>
<p>사내 AX 공모전 플랫폼.<br>접수·AI 요약·심사·보관을 한곳에서.</p>
<p><b>15명 참가 · 15건 제출</b><br>제출 자료 수기 정리 0건</p>
<a href="projects/modoo-kumsol/README.md">자세히 보기 →</a>
</td>
<td width="33%" valign="top">
<a href="projects/clipdesk/README.md"><img src="assets/clipdesk/home-blur.webp" alt="클립데스크 화면(글자를 흐리게 처리)"></a>
<h3>클립데스크</h3>
<p>숏폼 운영 모니터.<br>업체별 일정·성과·보고를 한 화면에서.</p>
<p><b>업체 22곳 · 콘텐츠 282건</b><br>시트 여러 장을 앱 하나로</p>
<a href="projects/clipdesk/README.md">자세히 보기 →</a>
</td>
<td width="33%" valign="top">
<a href="projects/search-monitor/README.md"><img src="assets/search-monitor/dashboard-blur.webp" alt="검색 노출 모니터링 키트 화면(글자를 흐리게 처리)"></a>
<h3>병원 검색 노출 모니터링 키트</h3>
<p>네이버 검색 노출 순위를<br>매일 자동으로 검사합니다.</p>
<p><b>하루 약 300개 자동 검사</b><br>자동 검사 1회 3시간 25분(첫 버전) → 약 35분</p>
<a href="projects/search-monitor/README.md">자세히 보기 →</a>
</td>
</tr>
</table>

<br>

## 성과

| 숫자 | 내용 |
|---|---|
| **하루 약 300개** | 사람이 검색해 기록하던 노출 확인 키워드를 매일 오전 10시 자동 검사 |
| **3시간 25분 → 약 35분** | 키워드 288개 자동 검사 1회. 비교 기준: 자동 검사 첫 버전 → 동시 검사·간격 최적화 후(사람이 손으로 하던 시간과의 비교가 아닙니다) |
| **15명 · 15건** | 회사 전 인원 15명이 첫 사내 AI 전환(AX) 공모전에 참가해 기획서 15건 제출 |
| **22곳 · 282건** | 숏폼 운영 업체와 콘텐츠를 시트 여러 장에서 앱 하나로 이관 |
| **메뉴 14개 → 4묶음** | 운영 화면 개편, 24개 화면 × 5개 폭에서 깨짐·겹침·넘침 0 |

<br>

## 기술

| 분야 | 사용 기술 |
|---|---|
| 화면 | React, TypeScript, Vinext(Next.js 호환), Tailwind CSS, shadcn/ui, HTML·CSS·JavaScript |
| 서버·데이터 | Cloudflare Workers · D1 · R2 · Pages, Supabase(Auth · Postgres · RLS), Vercel |
| 자동화·수집 | Node.js, Playwright, OCR, Google Apps Script(시트·드라이브·메일) |
| AI | Claude API(요약·평가), Claude Code(AI 코딩 에이전트), 외부 AI 영상 생성 API 연동 |

<br>

## 일하는 방식

- **역할을 나눈 AI 코딩 에이전트** — 개발·디자인·QA는 역할별 에이전트가 각자의 작업 폴더(git worktree)에서 동시에 진행하고, 요구사항·검수·배포는 제가 맡습니다.
- **모듈 구조** — 기능은 독립 모듈로 만들어 넣고 빼기만으로 붙고 떨어지게 합니다. 여러 프로젝트가 쓰는 기능은 공용 모듈로 모아 재사용합니다.
- **보안 원칙** — 비밀값이 든 커밋은 자동 차단하고, 커밋 안 된 변경이 있으면 배포를 막습니다. 외부 검색은 검색 간격과 하루 상한을 두고, 캡차나 접근 제한이 나오면 멈추며 캡차는 우회하지 않습니다.
- **배포 전 측정** — 화면은 375·1024·1170·1280·1440px 다섯 폭에서 줄바꿈·겹침·가로 넘침을 자동 측정하고, 입력부터 결과 화면까지 실제로 눌러 본 뒤 배포합니다.

<br>

<sub>소개한 프로젝트의 코드와 데이터는 회사 업무용이라 비공개입니다. 사내 화면 캡처는 회사 확인 전까지 화면 구성만 보이게 흐리게 처리했습니다.</sub>
