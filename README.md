# AI워크노트 도구 모음 (aiworknote-tools)

설치·회원가입 없이 브라우저에서 바로 쓰는 무료 계산 도구 모음입니다. 모든 계산은 기기 안에서만 이루어지고 입력값은 어디에도 전송·저장되지 않습니다.

- **도구 모음 허브**: https://puengcurry05.github.io/aiworknote-tools/
- **2027 원천징수 2.2% 계산기**: https://puengcurry05.github.io/withholding-22-calc/ (저장소: [`puengcurry05/withholding-22-calc`](https://github.com/puengcurry05/withholding-22-calc))
- **2027 알바 고용보험 가입 판정기**: https://puengcurry05.github.io/aiworknote-tools/employment-insurance-2027/
- 블로그: https://aiworknotekr.tistory.com/ · 유튜브: https://www.youtube.com/@aiworknotekr

## 2027 알바 고용보험 가입 판정기

2027년 1월 1일부터 고용보험 가입 기준이 근로시간(주 15시간·월 60시간)에서 월 보수(시행령 입법예고안 80만 원)로 바뀌는 것을 즉시 판정합니다.

- 시급·주당 근무시간 또는 월 급여를 넣으면 2027년 월 보수 기준 가입 여부와 예외 4종(일용근로자·3개월 이상 계속근로·복수사업장 보수 합산 신청·기존 가입자 유지)을 판정
- 2026년 시간 기준(주 15시간·월 60시간)과 나란히 비교
- 예상 근로자 부담 고용보험료(월 보수 × 0.9%)와 인상안(1.0%) 참고 금액 계산
- 근거 법령: 고용보험법 일부개정법률(법률 제21473호), 고용보험법 시행령 개정안 입법예고(고용노동부공고 제2026-357호, 2026. 12. 22. 기준 공포 전)
- 상세 기능·법령·계산 로직: [`employment-insurance-2027/README.md`](employment-insurance-2027/README.md)
- 확인일: 2026-12-22

## 저장소 구조

| 경로 | 내용 |
|---|---|
| `index.html` | 도구 모음 허브 페이지 (CollectionPage JSON-LD, 두 도구로 연결) |
| `employment-insurance-2027/` | 2027 알바 고용보험 가입 판정기 — `index.html`, `favicon.svg`, `og-image.png`, `robots.txt`, `sitemap.xml`, `README.md` |
| `3a81586436afe050f7bc15e2e5420a3c.txt` | IndexNow 키 파일 |
| `.nojekyll` | GitHub Pages Jekyll 빌드 비활성화 |

## 기술 구성

- 순수 정적 HTML — 인라인 CSS·JS, 외부 요청 없음
- `WebApplication` + `FAQPage` JSON-LD, Open Graph/Twitter 카드, canonical, `robots.txt`, `sitemap.xml`
- GitHub Pages(`main` 브랜치 루트) 배포

## 면책

참고용 계산 도구이며 법률·세무·노동 자문이 아닙니다. 80만 원 기준은 시행령 입법예고안 기준으로, 시행령 공포 시 달라질 수 있습니다.
