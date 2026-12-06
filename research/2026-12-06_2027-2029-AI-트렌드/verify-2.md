# 원문 검증 결과 verify-2 (재시도, curl 경로)

- 검증일: 2026-12-06 / 대상: organized.md 3장(T1~T12)·4장(E1~E5) 전 항목 + 우선순위 항목(IEA B15~B17, Gartner 전력 B18·B19, McKinsey B13·B24, OECD B28, IMF B21·B22)
- 방법: WebFetch 대신 Bash curl(-sL -A Mozilla/5.0)로 요청. 챌린지 우회 시도는 하지 않았고, 대체 공식 경로는 호스트마다 1~3개만 시도했습니다.
- 결론: 27건 중 1건(E4)만 원문을 열어 대조했습니다. 나머지 26건은 열 수 없어 접근불가이며, 이는 수치가 맞고 틀림과 무관합니다.

| 항목ID | 주장 | 판정 | 원문 인용 | 발행일 | 확인한 URL | 비고 |
|---|---|---|---|---|---|---|
| T1 | Gartner: 2028년까지 제조·공급망에서 휴머노이드를 생산 단계로 확대하는 기업 20개 미만 | 접근불가 | - | 2026-01-21(주장) | https://www.gartner.com/en/newsroom/press-releases/2026-01-21-gartner-predicts-fewer-than-20-companies-will-scale-humanoid-robots-for-manufacturing-and-supply-chain-to-production-stage-by-2028 | Gartner(www.gartner.com) 403 Cloudflare 챌린지 'Just a moment...'; 대체 경로(/en/articles, /en/documents, /en/newsroom 목록)도 동일 403 |
| T2 | Gartner: 2027년까지 소형·과제특화 모델 사용량이 범용 LLM의 최소 3배 | 접근불가 | - | 2025-04-09(주장) | https://www.gartner.com/en/newsroom/press-releases/2025-04-09-gartner-predicts-by-2027-organizations-will-use-small-task-specific-ai-models-three-times-more-than-general-purpose-large-language-models | Gartner 동일 차단(같은 호스트 반복 403 확인) |
| T3 | 2028년까지 기업 생성형 AI 모델 60% 이상 도메인 특화 | 접근불가 | - | 미확인 | https://www.techtarget.com/ai/news/366620407/Generative-AI-models-like-DSLMs-outperform-LLMs-in-value | 접근불가(허용 목록 밖: www.techtarget.com) 프록시가 CONNECT 403 거부. Gartner 1차는 www.gartner.com 403 |
| T4 | Gartner: 2027년까지 GenAI 솔루션 40% 멀티모달(2023년 1%) | 접근불가 | - | 미확인 | https://www.gartner.com/en/articles/3-bold-and-actionable-predictions-for-the-future-of-genai | Gartner(www.gartner.com) 403 Cloudflare 챌린지 'Just a moment...'; 대체 경로(/en/articles, /en/documents, /en/newsroom 목록)도 동일 403 |
| T5 | Gartner AI PC 2028년 96%, 2027년 40 TOPS NPU, 2029년 프리미엄 폰 100% | 접근불가 | - | 2025-09-09(참고 URL) | https://www.gartner.com/en/newsroom/press-releases/2025-09-09-gartner-says-worldwide-generative-artificial-intelligence-smartphone-end-user-spending-to-total-us-dollars-298-billion-by-the-end-of-2025 | Gartner(www.gartner.com) 403 Cloudflare 챌린지 'Just a moment...'; 대체 경로(/en/articles, /en/documents, /en/newsroom 목록)도 동일 403. 문서-수치 매칭 불확실 상태 유지 |
| T6 | Gartner Top Strategic Technology Trends 2026 10개 트렌드 | 접근불가 | - | 2025-10-20(주장) | https://www.gartner.com/en/newsroom/press-releases/2025-10-20-gartner-identifies-the-top-strategic-technology-trends-for-2026 | Gartner(www.gartner.com) 403 Cloudflare 챌린지 'Just a moment...'; 대체 경로(/en/articles, /en/documents, /en/newsroom 목록)도 동일 403 |
| T7 | 2028년까지 기업 50% 이상 AI 보안 플랫폼 사용 | 접근불가 | - | 미확인 | (T6 보도자료와 동일) | Gartner(www.gartner.com) 403 Cloudflare 챌린지 'Just a moment...'; 대체 경로(/en/articles, /en/documents, /en/newsroom 목록)도 동일 403. 수치 출처 문서 자체가 특정되지 않음 |
| T8 | 가디언 에이전트 지출 1% 미만 -> 2028년 5~7% | 접근불가 | - | 2026-02-25(주장) | URL 불명(organized.md에 링크 없음) | 링크가 없어 시도 불가. Gartner Market Guide는 www.gartner.com 403 영역(유료 문서 가능성) |
| T9 | Gartner Top Strategic Technology Trends 2027 | 접근불가 | - | 2026-10-20(주장) | https://www.gartner.com/en/newsroom/press-releases/2026-10-20-gartner-identifies-the-top-strategic-technology-trends-for-2027; 2차 https://www.networkworld.com/article/4238030/gartners-top-tech-trends-for-2027-expand-and-accelerate.html | Gartner(www.gartner.com) 403 Cloudflare 챌린지 'Just a moment...'; 대체 경로(/en/articles, /en/documents, /en/newsroom 목록)도 동일 403; 2차 접근불가(허용 목록 밖: www.networkworld.com) 프록시가 CONNECT 403 거부 |
| T10 | Gartner 데이터센터 전력 2026년 565 TWh(+26%), 2027년 702 TWh | 접근불가 | - | 2026-06-10(주장) | https://www.gartner.com/en/newsroom/press-releases/2026-06-10-gartner-says-data-center-electricity-demand-to-grow-26-percent-in-2026 | Gartner(www.gartner.com) 403 Cloudflare 챌린지 'Just a moment...'; 대체 경로(/en/articles, /en/documents, /en/newsroom 목록)도 동일 403 |
| T11 | HBM 시장: Micron 2028년 약 1,000억 달러, SK hynix 연 30%, BI 2030년 약 1,300억 달러 | 접근불가 | - | 미확인 | TechRadar/Tom's Hardware/Stocktwits(URL 미기재), Micron IR(investor.micron.com) | 접근불가(허용 목록 밖: www.techradar.com, www.tomshardware.com, investor.micron.com) 프록시가 CONNECT 403 거부 (모두 프록시 403). 기업 IR 1차도 불가 |
| T12 | Counterpoint: AI 서버 ASIC용 HBM 수요 2028년까지 35배 | 접근불가 | - | 미확인 | https://counterpointresearch.com/jp/insights/HBM-Demand-for-AI-Server-Compute-ASICs-to-Grow-35x-by-2028 | 접근불가(허용 목록 밖: counterpointresearch.com) 프록시가 CONNECT 403 거부 |
| E1 | OECD: 평균 OECD 국가에서 AI가 연 0.2~0.6%p MFP 증가에 기여 가능 | 접근불가 | - | 2026-12(주장) | https://www.oecd.org/en/about/news/speech-statements/2026/12/launch-of-the-oecd-economic-outlook-remarks-by-oecd-secretary-general-mathias-cormann.html | OECD(www.oecd.org) 403 Cloudflare 챌린지; 대체 경로(/en/publications/2024/06/...html) 동일 403 |
| E2 | OECD 세계 성장률 2026년 3.2%, 2027·2028년 각 3.3% | 접근불가 | - | 미확인 | (E1 연설 URL; 2차 LetsDataScience) | OECD(www.oecd.org) 403 Cloudflare 챌린지; 대체 경로(/en/publications/2024/06/...html) 동일 403; 2차 호스트도 허용 목록에 없을 가능성(시도 URL 없음) |
| E3 | IMF WEO 세계 성장률 올해 3.1%, 2027년 3.4% | 접근불가 | - | 미확인 | https://www.nbcnewyork.com/news/national-international/imf-forecast-world-growth-risks-ai-boom-debt/6558681/?amp=1; IMF 대체 https://www.imf.org/en/publications/weo | 접근불가(허용 목록 밖: www.nbcnewyork.com) 프록시가 CONNECT 403 거부; IMF(www.imf.org) 403 Akamai 'Access Denied'; 대체 경로(WEO 허브, F&D 구형 URL, -/media PDF) 동일 403 |
| E4 | Goldman Sachs: 광범위 도입 시 미국 노동자 6~7% 대체(범위 3~14%), 현 활용 사례만이면 고용 2.5% 위험, 선진국 노동생산성 약 +15%, 전환기 실업률 약 +0.5%p 일시 | 원문확인 | "Innovation related to artificial intelligence (AI) could displace 6-7% of the US workforce if AI is widely adopted. But the impact is likely to be transitory..." / "The 6-7% estimate for job displacement from AI is the team's baseline assumption, but they write that displacement rates could vary from 3% to 14% under different assumptions." / "If current AI use cases were expanded across the economy and reduced employment proportionally to efficiency gains, an estimated 2.5% of US employment would be at risk of related job loss." / "Our economists estimate that generative AI will raise the level of labor productivity in the US and other developed markets by around 15% when fully adopted and incorporated into regular production. That would translate into a half-percentage-point rise in the unemployment rate above its trend during the AI transition period..." | Aug 13, 2025 | https://www.goldmansachs.com/insights/articles/how-will-ai-affect-the-global-workforce | curl 200으로 열림. 표기 미세 차이: 원문은 'displace'(대체)와 'US workforce'. 'transitory'는 원문 확인, 목표 연도 없음도 일치. 발행일은 정리본 '2025-08'과 일치(2025-08-13). Fortune 2026-01-13 보도는 이번에 열지 않음 |
| E5 | McKinsey Superagency: AI 장기 기회 $4.4조 생산성 성장 잠재력, 직원 3,613명·C레벨 238명 | 접근불가 | - | 2025-01(주장) | https://www.mckinsey.com/capabilities/mckinsey-digital/our-insights/superagency-in-the-workplace-empowering-people-to-unlock-ais-full-potential-at-work | McKinsey(www.mckinsey.com) 연결 실패: HTTP/2 INTERNAL_ERROR 또는 30초 타임아웃(HTTP/1.1 재시도도 동일). 프록시 거부 메시지는 없어 허용 여부는 불명; 대체 경로(featured-insights 차트, /~/media PDF)도 실패 |
| B13 | McKinsey: 2030년까지 데이터센터 투자 $6.7조, 219GW(AI 156GW) | 접근불가 | - | 미확인 | https://www.mckinsey.com/featured-insights/charts/data-center-demands; IMF F&D https://www.imf.org/en/publications/fandd/issues/2026/03/point-of-view-ai-can-lift-global-growth-marcello-estevao | McKinsey(www.mckinsey.com) 연결 실패: HTTP/2 INTERNAL_ERROR 또는 30초 타임아웃(HTTP/1.1 재시도도 동일). 프록시 거부 메시지는 없어 허용 여부는 불명; 대체 경로(featured-insights 차트, /~/media PDF)도 실패; IMF(www.imf.org) 403 Akamai 'Access Denied'; 대체 경로(WEO 허브, F&D 구형 URL, -/media PDF) 동일 403 |
| B15 | IEA Energy and AI: 2030년 약 945 TWh, 연평균 약 15%, 2035년 700~1,700 TWh | 접근불가 | - | 2025-04 추정 | https://www.iea.org/reports/energy-and-ai/executive-summary | IEA(www.iea.org) 403 Cloudflare 챌린지; 대체 경로(/reports/energy-and-ai, /news/...) 동일 403. 이번 시도에서 945 TWh 값은 검증되지 않음 |
| B16 | IEA Key Questions: 2025년 데이터센터 전력 증가율 17%(뉴스 릴리스) vs 거의 20%(슬라이드) | 접근불가 | - | 2026(주장) | https://www.iea.org/reports/key-questions-on-energy-and-ai/executive-summary; https://www.iea.org/news/data-centre-electricity-use-surged-in-2025-even-with-tightening-bottlenecks-driving-a-scramble-for-solutions | IEA(www.iea.org) 403 Cloudflare 챌린지; 대체 경로(/reports/energy-and-ai, /news/...) 동일 403. 17% vs 거의 20% 충돌은 해소 못함. 7장 채택(17%)은 근거가 여전히 2차 요약뿐 |
| B17 | IEA WEO 2026 SPS: 데이터센터 전력 2030년 약 1,000 TWh | 접근불가 | - | 2026-11-19 추정 | https://www.spglobal.com/energy/en/news-research/latest-news/electric-power/111926-ai-boom-set-to-double-data-center-power-demand-by-2030-iea | 접근불가(허용 목록 밖: www.spglobal.com) 프록시가 CONNECT 403 거부; IEA 1차는 www.iea.org 403 |
| B18 | Gartner 데이터센터 전력 2025-11: 448 TWh -> 2030년 980 TWh | 접근불가 | - | 2025-11-17(주장) | https://www.gartner.com/en/newsroom/press-releases/gartner-says-electricity-demand-for-data-centers-to-grow-16-percent-in-2025-and-double-by-2030 | Gartner(www.gartner.com) 403 Cloudflare 챌린지 'Just a moment...'; 대체 경로(/en/articles, /en/documents, /en/newsroom 목록)도 동일 403 |
| B19 | Gartner 2030년 약 1,200 TWh | 접근불가 | - | 미확인 | URL 없음(2차 보도만) | 시도할 URL 없음. 7장 B18 vs B19 충돌은 미해소 |
| B21 | IMF WP/25/076 시나리오: TFP 5년 +1.8%, 10년 +2.4%, 성장률 거의 4% | 접근불가 | - | 2025(주장) | https://www.imf.org/-/media/files/publications/wp/2025/english/wpiea2025076-print-pdf.pdf.md; 변형 .pdf | IMF(www.imf.org) 403 Akamai 'Access Denied'; 대체 경로(WEO 허브, F&D 구형 URL, -/media PDF) 동일 403 |
| B22 | IMF 2024 블로그: AI로 세계 성장률 최대 0.8%p, 2030년 기준 2.8% | 접근불가 | - | 2024-04-10(주장) | https://www.imf.org/en/blogs/articles/2024/04/10/world-must-prioritize-productivity-reforms-to-revive-medium-term-growth | IMF(www.imf.org) 403 Akamai 'Access Denied'; 대체 경로(WEO 허브, F&D 구형 URL, -/media PDF) 동일 403 |
| B24 | McKinsey 2023: 연 $2.6~4.4조, 2040년까지 노동생산성 연 0.1~0.6% | 접근불가 | - | 2023-06(주장) | https://www.mckinsey.com/mgi/our-research/the-economic-potential-of-generative-ai-the-next-productivity-frontier/ | McKinsey(www.mckinsey.com) 연결 실패: HTTP/2 INTERNAL_ERROR 또는 30초 타임아웃(HTTP/1.1 재시도도 동일). 프록시 거부 메시지는 없어 허용 여부는 불명; 대체 경로(featured-insights 차트, /~/media PDF)도 실패 |
| B28 | OECD Miracle or myth: 10년 TFP 연 0.25~0.6%p, 노동생산성 0.4~0.9%p | 접근불가 | - | 미확인 | https://www.oecd.org/en/publications/miracle-or-myth-assessing-the-macroeconomic-productivity-gains-from-artificial-intelligence_b524a072-en.html | OECD(www.oecd.org) 403 Cloudflare 챌린지; 대체 경로(/en/publications/2024/06/...html) 동일 403 |

## 호스트별 접속 결과

| 호스트 | 결과 | 원인 |
|---|---|---|
| www.goldmansachs.com | 열림(200) | E4 대조 완료 |
| www.idc.com | 열림(200, 홈페이지·B2 보도자료 URL) | 이번 3·4장 범위 항목 없음, 본문 대조는 하지 않음 |
| www.forrester.com | 열림(200, G5 보도자료 URL) | 3·4장 범위 밖이라 본문 대조는 하지 않음 |
| www.gartner.com | 막힘(403) | 사이트의 Cloudflare 챌린지. 허용 목록 문제가 아님. 대체 경로도 403 |
| www.iea.org | 막힘(403) | 사이트의 Cloudflare 챌린지. 대체 경로도 403 |
| www.oecd.org | 막힘(403) | 사이트의 Cloudflare 챌린지. 대체 경로도 403 |
| www.imf.org | 막힘(403) | Akamai Access Denied. 대체 경로 PDF·WEO 허브도 403 |
| www.mckinsey.com | 막힘(연결 실패) | HTTP/2 INTERNAL_ERROR 또는 타임아웃. 프록시 거부 메시지 없음, 원인 불명 |
| 허용 목록 밖(프록시 CONNECT 403) | www.techtarget.com, counterpointresearch.com, www.nbcnewyork.com, www.techradar.com, www.tomshardware.com, investor.micron.com, www.sec.gov, www.spglobal.com, www.networkworld.com, www.bcg.com | 추가 허용이 필요한 호스트 |
| 기타 연결 실패(000) | read.oecd-ilibrary.org, iea.blob.core.windows.net | 프록시 허용 여부 미확인 |

## 수정필요 항목

없음. 원문과 다르다고 확인된 수치는 없습니다(원문을 연 것은 E4뿐이며 일치).

## 판정별 건수

원문확인 1 / 수정필요 0 / 접근불가 26 / 원문모호 0 (합계 27)
