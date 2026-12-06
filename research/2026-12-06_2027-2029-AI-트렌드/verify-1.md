# verify-1: 1장(G1~G9)·2장(A1~A12) 원문 대조

- 검증일: 2026-12-06 / 방법: WebFetch 대신 Bash curl(`-sL -A "Mozilla/5.0"`) + 파이썬 HTML 텍스트 추출. 작업 파일: `/tmp/claude-0/s/029019580331/scratchpad/v1/`
- 범위: organized.md 1장·2장 전 항목(21건) + 요청 우선순위에 명시된 McKinsey·OECD·IMF·Goldman 고용 항목(E1~E5, 4장, 추가 5건). 새 주장은 추가하지 않았습니다.
- 우회 도구·헤더 조작은 쓰지 않았습니다. 챌린지(Cloudflare/Akamai)가 오면 접근불가로 기록했습니다.

## 판정표

| 항목ID | 주장 | 판정 | 원문 인용 | 발행일 | 확인한 URL | 비고 |
|---|---|---|---|---|---|---|
| G1 | Gartner 2027 AI 총지출 개정 이력($3.34조→$3.64조→약 $4.05조) | 접근불가 | (없음) | - | https://www.gartner.com/en/newsroom/press-releases/2026-11-12-gartner-forecasts-artificial-intelligence-infrastructure-spending-to-represent-59-percent-of-total-global-artificial-intelligence-spending-in-2027 | HTTP 403, 본문이 "Just a moment..." 챌린지 페이지(10KB). 허용 호스트에서 같은 수치를 담은 문서를 찾지 못함(idc.com·forrester.com·goldmansachs.com에 Gartner 수치 없음). 나머지 3건 URL은 같은 도메인이라 재시도하지 않음 |
| G2 | Gartner 2027 구성(인프라 $2.4조 등) | 접근불가 | (없음) | - | G1과 동일 문서 | 위와 같음 |
| G3 | Gartner GenAI SW 지출 $299B→$895B | 접근불가 | (없음) | - | https://www.gartner.com/en/documents/6321447 | HTTP 403 |
| G4 | IDC 2028 AI 지출 $815.9B(CAGR 32.9%, GenAI $284.2B) | 접근불가 | (없음) | - | https://www.idc.com/resource-center/press-releases/ (목록), https://www.idc.com/getdoc.jsp?containerId=prUS53894225 | 원자료에 정확한 URL이 없음. idc.com 보도자료 목록에서 "815.9" 문구를 찾지 못했고, getdoc 링크는 my.idc.com(프록시 403)로 넘어가 열리지 않음. 추정 URL(중국 AI 투자 보도자료)도 연결 실패 |
| G5 | Forrester: 2027년 AI가 기업 기술 지출의 20%(5달러 중 1달러), 전 세계 기술 지출 $6.1조 | 원문확인(일부 단서) | 제목 "Forrester's 2027 Technology And Security Predictions: AI Will Account For 20% Of All Business Technology Spend" / 본문 "with global technology spending forecasted to reach $6.1 trillion in 2027" / Leaver: "AI will command an unprecedented share of technology budgets in 2027" / 예측 허브 페이지: "AI will account for 20% of business technology spending in 2027." | 2026-10-21 | https://www.forrester.com/press-newsroom/forresters-2027-technology-and-security-predictions-ai-will-account-for-20-of-all-business-technology-spend/ ; https://www.forrester.com/predictions/ | 20%와 $6.1조는 일치. 발행일은 organized.md가 "정확한 일자 모름"이라 했으나 2026-10-21로 확정됨. "5달러 중 1달러" 문구는 본문에서 찾지 못했으며(20%의 환산 표현), "블로그는 $6조 초과"도 확인하지 못함. 20%는 제목·허브 요약에 있고 본문 상세 서술은 없음 |
| G6 | Goldman: 5대 하이퍼스케일러 AI 인프라 지출 2027년 약 $1.2조(2026년 $8,000억), 컨센서스 $1.1조 | 접근불가 | (없음) | - | https://www.pymnts.com/big-tech/2026/goldman-sachs-projects-big-tech-ai-infrastructure-spending-to-hit-1-2-trillion-in-2027/ | 접근불가(허용 목록 밖: www.pymnts.com), 프록시 403. goldmansachs.com의 대체 문서는 insights 목록·"what-will-determine-the-durability-of-the-ai-investment-cycle"(대담, $1.2조 수치 없음)·AI 투자 관련 기사 2건을 열었으나 이 수치를 찾지 못함. 1차 Goldman 문서 URL 확보 필요 |
| G7 | Goldman capex $1.4조(2027년까지 거의 3배) | 접근불가 | (없음) | - | https://seekingalpha.com/news/4501906-us-hyperscalers-capex-to-almost-triple-to-14t-by-2027-goldman-sachs-says | 접근불가(허용 목록 밖: seekingalpha.com), 프록시 403 |
| G8 | Goldman 2026~2031 누적 약 $7.6조, 손익분기 연 약 $3,000억 AI 매출 | 접근불가 | (없음) | - | https://www.pymnts.com/... (G6과 동일) | 접근불가(허용 목록 밖: www.pymnts.com). Cryptobriefing 미시도(허용 목록 밖으로 판단) |
| G9 | Forrester: 계획된 AI 지출의 25%가 2027년으로 연기 | 원문확인 | "Enterprises will delay 25% of AI spend into 2027. AI value is failing to land: Only 15% of AI decision-makers reported an EBITDA lift for their organization in the past 12 months" | 2025-10-08 (블로그 표기 "Oct 8 2025") | https://www.forrester.com/blogs/predictions-2026-ai-moves-from-hype-to-hard-hat-work/ | 인용 출처 The Register(theregister.com/2025/10/28/...)는 접근불가(허용 목록 밖: www.theregister.com)였으나 Forrester 1차 블로그에서 직접 확인. organized.md는 "The Register(2차, 2025-10-28)"로 적었으므로 1차 URL·발행일(2025-10-08)로 교체 권장. 신뢰도는 "참고"→"확정" 상향 가능 |
| A1 | Gartner: 2028년까지 기업용 SW 앱의 33%가 에이전틱 AI 포함, 일상 의사결정 15% 자율 | 접근불가 | (없음) | - | https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027 | HTTP 403 챌린지. 허용 호스트에 같은 수치 없음 |
| A2 | Gartner: 2027년 말까지 에이전틱 AI 프로젝트 40% 이상 취소 | 접근불가 | (없음) | - | A1과 동일 | 삼성SDS 인사이트(samsungsds.com)는 이번 범위·허용 목록에 없어 미시도 |
| A3 | Gartner: 2028년까지 과반 기업이 보조형 AI 비용 지불 중단 | 접근불가 | (없음) | - | https://www.gartner.com/en/newsroom/press-releases/2026-04-02-gartner-expects-most-enterprises-to-abandon-assistive-ai-for-outcome-focused-workflow-by-2028 | Gartner 챌린지/403으로 재시도 생략("most" vs "over half" 표현 차이는 해소 못함) |
| A4 | Gartner 2026 Hype Cycle for Agentic AI, 기대 정점 | 접근불가 | (없음) | - | https://www.gartner.com/en/articles/hype-cycle-for-agentic-ai | Gartner 403 (같은 도메인, 개별 재시도 생략) |
| A5 | Gartner: 2029년까지 일반 고객서비스 이슈 80% 자율 해결, 운영비 30% 절감 | 접근불가 | (없음) | - | https://www.gartner.com/en/newsroom/press-releases/2025-03-05-gartner-predicts-agentic-ai-will-autonomously-resolve-80-percent-of-common-customer-service-issues-without-human-intervention-by-20290 | Gartner 403 (같은 도메인, 개별 재시도 생략). 참고: organized.md의 이 URL은 끝이 "...by-20290"로 오타 의심 |
| A6 | IDC FutureScape 2026: 2028년 엔터프라이즈 앱 70%가 가격·계약·고객 접점 최적화에 AI 에이전트 사용 / G2000 70%가 AI 에이전트 의사결정 지속 검증(현재 14%) | 수정필요 | FS2026 페이지에는 두 문장 모두 없음(페이지 전체에 "14%" 없음). 70%·14% 문장은 FS2027 보도자료에 있음: "by 2028, 70% of Global 2000 (G2000) enterprises will be able to continuously verify decisions their AI agents are making, up from 14% today." FS2026 페이지의 70% 관련 문장은 "By 2028, pure seat-based pricing will be obsolete as AI agents rapidly replace manual repetitive tasks with digital labor, forcing 70% of vendors to refactor their value proposition into new models." | FS2026: 2025-10-23 / FS2027: 2026-10-27 | https://www.idc.com/resource-center/press-releases/idc-futurescape-2026-predictions-reveal-the-rise-of-agentic-ai-and-a-turning-point-in-enterprise-transformation/ ; https://www.idc.com/resource-center/press-releases/idc-futurescape-2027-predicts-60-of-enterprises-will-run-a-majority-of-their-business-processes-ai-first-by-2029-up-from-13-in-2026/ | 수정: "G2000 70%가 AI 에이전트 의사결정을 지속 검증(현재 14%)"의 출처를 FS2026이 아닌 FS2027(2026-10-27)로 바꾸고 일자도 수정. "엔터프라이즈 앱의 70%가 가격·계약·고객 접점 최적화에 AI 에이전트 사용"은 FS2026·FS2027 두 페이지 어디에도 없어 근거 없음(FS2026의 70%는 "벤더의 70%가 가치 제안을 재편") |
| A7 | IDC: 2027년까지 기업의 절반이 AI 에이전트 사용 / 블로그: 기업의 절반이 AI 에이전트로 협업 방식 재설계 | 원문모호 | FS2026 보도자료·블로그 어디에도 "절반/50%"와 2027 결합 문장이 없음. 블로그에 있는 관련 문장: "IDC predicts that by 2026, 40% of all G2000 job roles will involve collaboration with AI agents" / "IDC predicts that by 2027, 40% of organizations will invest in AI-infused data architectures" | 보도자료 2025-10-23 / 블로그 2025-11-05 | https://www.idc.com/resource-center/blog/innovation-at-the-core-how-agentic-ai-will-redefine-business-growth/ ; FS2026 보도자료(위) | 해당 "절반" 문장을 두 문서에서 찾지 못함. 보도자료는 "by 2030, 45% of organizations will orchestrate AI agents at scale"를 제시함. 다른 IDC 문서(중국어판 등)일 가능성. 사용 보류 권장 |
| A8 | IDC: 2027년까지 G2000 에이전트 사용 10배·호출량 1,000배, AI 에이전트 80%가 실시간·문맥적 데이터 필요 | 원문모호 | 열람한 IDC 3개 문서(FS2026 보도자료, FS2026 블로그, FS2027 보도자료)에서 해당 문장 없음 | - | 위 3개 URL | 원자료가 중국어 번역 자료(2차)라 영문 원문 미특정. 미확인 유지 |
| A9 | IDC FS2027: 2029년까지 G2000의 60%가 업무 프로세스 대부분을 AI-first로 운영(2026년 13%) / 설문: 2026년 7월까지 95.4%가 평균 11개 프로덕션 워크플로에 에이전트 배포 | 원문확인 | "IDC predicts that by 2029, 60% of Global 2000 (G2000) enterprises will run most of their business processes AI-first." / 제목 "...Run a Majority of Their Business Processes AI-first by 2029, up from 13% in 2026" / "In IDC's Future Enterprise Resiliency and Spending Survey, 95.4% enterprises have deployed agents into an average 11 production workflows through July 2026, and their monthly inference budget is close to $118,000." | 2026-10-27 (본문 "October 27, 2026"; 중국어판 11-03과의 차이는 로컬 페이지 표기 차로 보임) | https://www.idc.com/resource-center/press-releases/idc-futurescape-2027-predicts-60-of-enterprises-will-run-a-majority-of-their-business-processes-ai-first-by-2029-up-from-13-in-2026/ | 60%·13%·95.4%·11개 모두 일치. 95.4%는 FERS Wave 4(2026-07, n=1,835) 설문 실측 확인. 단 "G2000"이 60% 예측의 대상이며, 95.4%의 모집단은 "enterprises"로만 표기(G2000 한정 아님). 부수 정보: 월 추론예산 약 $118,000 |
| A10 | Forrester: 2027년 B2B 구매 결정의 75%에 AI 에이전트 영향, 일자 2026-10-21 | 원문확인(표현 단서) | 보도자료 제목 "Forrester's 2027 B2B Go-To-Market Predictions: AI Agents Will Influence 75% Of B2B Purchase Decisions" / 본문은 "business buyers will increasingly deploy AI agents to handle tasks across the buying process... While truly autonomous buying will remain concentrated in high-volume, low-risk, and repeatable purchases"(75% 수치는 본문에 없음) / Forrester 블로그: "Agentic buying will play a role in 75% of B2B purchases." / 블로그 허브: "Agentic buying will touch 75% of B2B purchases by 2027." | 2026-10-21(보도자료) / 블로그 2026-10-28 | https://www.forrester.com/press-newsroom/forresters-2027-b2b-go-to-market-predictions-ai-agents-will-influence-75-of-b2b-purchase-decisions/ ; https://www.forrester.com/blogs/predictions-2027-ai-takes-over-business-buying-but-humans-retain-control/ | 75%와 일자 일치. 정의 불확실성 해소: 제목은 "구매 결정에 영향(influence 75% of purchase decisions)", 블로그는 "B2B 구매의 75%에서 에이전틱 구매가 역할(play a role in 75% of B2B purchases)". 두 표현이 다르므로 쓸 때 "75%의 B2B 구매에서 에이전틱 구매가 역할"로 쓰고 "75%를 AI가 결정"으로 확대하지 말 것 |
| A11 | Forrester 2027: 오픈웨이트 모델이 AI 토큰의 절반·기업 지출 5%, 컨텍스트 레이어 4곳 중 1곳만 프로덕션 지원 | 접근불가 | (없음) | - | https://www.theregister.com/a/5304466 | 접근불가(허용 목록 밖: www.theregister.com), 프록시 403. Forrester 2027 기술·보안 보도자료(2026-10-21) 본문에는 이 두 수치가 없었음(비NVIDIA 가속기 RFP 4분의 1, AI 생성 코드 장애 등만 있음). 관련 Forrester 블로그(prepare-for-new-infrastructure-demands)는 열었으나 해당 수치 미발견 |
| A12 | BCG: 에이전틱 AI가 AI 총가치에서 차지하는 비중 17%(2025)→2028년 29% | 접근불가 | (없음) | - | https://www.bcg.com/press/30september2025-ai-leaders-outpace-laggards-revenue-growth-cost-savings | 접근불가(허용 목록 밖: www.bcg.com), 프록시 연결 거부(curl 000) |

### 추가: 요청 우선순위에 명시된 4장 항목(E1~E5)

| 항목ID | 주장 | 판정 | 원문 인용 | 발행일 | 확인한 URL | 비고 |
|---|---|---|---|---|---|---|
| E1 | OECD: AI가 평균 OECD 국가에서 연 0.2~0.6%p 다요소생산성 증가 기여 가능 | 접근불가 | (없음) | - | https://www.oecd.org/en/about/news/speech-statements/2026/12/launch-of-the-oecd-economic-outlook-remarks-by-oecd-secretary-general-mathias-cormann.html | HTTP 403, "Just a moment..." Cloudflare 챌린지. www.oecd.org 루트도 403 |
| E2 | OECD 세계 성장률 2026 3.2%, 2027·2028 각 3.3% | 접근불가 | (없음) | - | 위와 같은 oecd.org 경로 | 같은 챌린지. 별도 URL 없음 |
| E3 | IMF WEO 세계 성장률 3.1%(올해), 2027 3.4% | 접근불가 | (없음) | - | https://www.imf.org/en/publications/weo, https://www.imf.org/robots.txt | HTTP 403 "Access Denied"(Akamai). NBC New York(2차)는 허용 목록 밖으로 미시도 |
| E4 | Goldman: 광범위 도입 시 미국 노동자 6~7% 대체(범위 3~14%), 현 사례 확대 시 2.5% 위험, 선진국 생산성 약 +15%, 전환기 실업률 약 +0.5%p | 원문확인 | "Innovation related to artificial intelligence (AI) could displace 6-7% of the US workforce if AI is widely adopted. But the impact is likely to be transitory as new job opportunities created by the technology ultimately put people to work in other capacities" / "displacement rates could vary from 3% to 14% under different assumptions" / "an estimated 2.5% of US employment would be at risk of related job loss" / "...in the US and other developed markets by around 15% when fully adopted and incorporated into regular production. That would translate into a half-percentage-point rise in the unemployment rate above its trend during the AI transition period" | 2025-08-13 | https://www.goldmansachs.com/insights/articles/how-will-ai-affect-the-global-workforce | 모든 수치 일치. 발행일은 "2025-08"로만 적혀 있었으나 2025-08-13으로 구체화. "목표 연도 미명시"도 일치. Fortune 보도(2026-01-13)는 허용 목록 밖이라 미확인 |
| E5 | McKinsey Superagency: $4.4조 생산성 성장 잠재력, 직원 3,613명·C레벨 238명 | 접근불가 | (없음) | - | https://www.mckinsey.com/capabilities/mckinsey-digital/our-insights/superagency-in-the-workplace-empowering-people-to-unlock-ais-full-potential-at-work | www.mckinsey.com 터널은 열리나 HTTPS 응답 중 오류(HTTP/2 INTERNAL_ERROR, `--http1.1`도 curl 000). 호스트 허용은 되어 있어 사이트 측 차단/연결 거부로 보임 |

## 판정별 건수

- 대상 21건(1·2장): 원문확인 3(G5, G9, A9) + 원문확인(표현 단서) 1(A10) = 4 / 수정필요 1(A6) / 원문모호 2(A7, A8) / 접근불가 14(G1, G2, G3, G4, G6, G7, G8, A1, A2, A3, A4, A5, A11, A12)
- 추가 5건(E1~E5): 원문확인 1(E4) / 접근불가 4(E1, E2, E3, E5)
- 전체 26건: 원문확인 5 / 수정필요 1 / 원문모호 2 / 접근불가 18

## 호스트별 열림/막힘

| 호스트 | 결과 | 사유 |
|---|---|---|
| www.idc.com | 열림 | 4개 문서 200 OK(FS2027, FS2026, 블로그, $632B 가이드). 단 getdoc.jsp 링크는 my.idc.com으로 가며 막힘 |
| my.idc.com | 막힘 | 프록시 403(허용 목록 밖) |
| www.forrester.com | 열림 | 보도자료 2건·블로그·예측 허브 200 OK |
| www.goldmansachs.com | 열림 | 200 OK. 고용 기사 확인. 2027 capex 수치를 담은 1차 문서는 URL을 특정하지 못함 |
| www.gartner.com | 막힘 | 403, Cloudflare "Just a moment..." 챌린지 (G1·A1 확인, 문서 6321447도 403) |
| www.oecd.org | 막힘 | 403, Cloudflare 챌린지 |
| www.imf.org | 막힘 | 403 "Access Denied"(Akamai) |
| www.mckinsey.com | 막힘 | 터널은 열리나 연결 오류(HTTP/2 INTERNAL_ERROR, 재시도 포함 000) |
| 접근불가(허용 목록 밖: www.pymnts.com) | 막힘 | 프록시 403 |
| 접근불가(허용 목록 밖: www.theregister.com) | 막힘 | 프록시 연결 거부 |
| 접근불가(허용 목록 밖: www.bcg.com) | 막힘 | 프록시 연결 거부 |
| 접근불가(허용 목록 밖: seekingalpha.com) | 막힘 | 프록시 연결 거부 |
| WebFetch | 미사용 | 이전 시도에서 DNS 오류로 확인돼 curl로 대체 |

더 허용이 필요한 호스트: www.pymnts.com(G6·G8), www.theregister.com(A11; G9은 Forrester 1차로 해소), www.bcg.com(A12), seekingalpha.com(G7), my.idc.com(IDC getdoc 링크). Gartner·OECD·IMF는 호스트 허용 문제가 아니라 사이트 봇 차단이라 허용 목록으로 해결되지 않음. McKinsey는 허용돼 있으나 응답 오류.

## organized.md 수정 필요 항목 요약

1. A6 (수정필요): "G2000의 70%가 AI 에이전트 의사결정을 지속 검증(현재 14%)"은 FS2026이 아니라 FS2027(2026-10-27)의 문장입니다. 출처 URL과 일자를 바꾸세요. "엔터프라이즈 앱의 70%가 가격·계약·고객 접점 최적화에 AI 에이전트 사용"은 열람한 IDC 문서에 없으므로 삭제하거나 "미확인"으로 내리세요.
2. A7·A8 (원문모호): IDC FS2026 보도자료·블로그에서 "2027년 기업의 절반이 AI 에이전트 사용"과 "10배·1,000배" 문장을 찾지 못했습니다. 신뢰도 "참고"/"미확인" 유지하거나 본문 사용을 보류하세요.
3. G9: 1차 출처가 Forrester 블로그(2025-10-08)로 확인됐으므로 출처·일자를 교체하고 신뢰도를 상향할 수 있습니다.
4. G5: 발행일을 2026-10-21로 확정할 수 있습니다. "5달러 중 1달러" 환산은 원문에서 확인되지 않았으니 "20%"만 쓰세요.
5. A10: 75%는 "에이전틱 구매가 B2B 구매의 75%에서 역할을 한다"(블로그 표현)로 쓰고, 제목의 "구매 결정에 영향" 표현과 구분하세요. 일자 2026-10-21 확정.
6. A9: 60%·13%·95.4% 확정. 95.4%의 모집단은 G2000 한정이 아닌 "enterprises"입니다.
7. A5: URL 끝이 "by-20290"로 오타일 가능성이 있으니 재확인하세요.
8. E4: 발행일 2025-08-13으로 구체화 가능.
9. Gartner 항목(G1~G3, A1~A5)은 원문 대조를 하지 못했습니다. 현재 "확정" 표기는 "검색 요약 수준 확정"이며 원문 확인 완료가 아닙니다. 산출물에서 Gartner 수치를 쓸 때 이 한계를 유지해야 합니다.
