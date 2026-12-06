# verify-2: 3장(핵심 기술 트렌드)·4장(생산성·거시경제·고용) 원문 대조 결과

- 검증일: 2026-12-06
- 결과 요약: 원문확인 0 / 수정필요 0 / 접근불가 21 / 원문모호 0
- 접근불가 사유(공통): WebFetch가 모든 호스트에서 DNS 해석 실패(`getaddrinfo ENOTFOUND`)를 반환했습니다. 세션 안내와 달리 www.gartner.com, www.iea.org, iea.org, www.oecd.org, www.goldmansachs.com, www.mckinsey.com, www.imf.org 가 이 세션의 허용 도메인에 실제로 반영되지 않은 것으로 보입니다. 도구 안내에 따라 호스트별 1회 시도 후 추가 시도와 우회를 하지 않았습니다. 검색 요약(WebSearch)은 원문이 아니므로 판정 근거로 쓰지 않았습니다. 인용문이 없으므로 모든 항목을 "접근불가"로 둡니다.
- 조치 필요: 위 호스트(및 idc.com, forrester.com, techtarget.com, counterpointresearch.com, 기타 2차 매체)를 세션 네트워크 허용 목록에 추가한 뒤 재실행해야 합니다. 재실행 시 아래 우선순위 순서를 권장합니다.

| 항목ID | 주장 | 판정 | 원문 인용 | 발행일 | 확인한 URL | 비고 |
|---|---|---|---|---|---|---|
| T1 | Gartner: 2028년까지 휴머노이드를 생산 단계로 확대하는 기업 20개 미만, 초기 시험 단계 넘는 기업 100개 미만 | 접근불가 | 없음 | 미확인 | https://www.gartner.com/en/newsroom/press-releases/2026-01-21-gartner-predicts-fewer-than-20-companies-will-scale-humanoid-robots-for-manufacturing-and-supply-chain-to-production-stage-by-2028 | DNS 실패(ENOTFOUND www.gartner.com). 우선순위 1 |
| T2 | Gartner: 2027년까지 소형·과제특화 모델 사용량이 범용 LLM의 최소 3배 | 접근불가 | 없음 | 미확인 | https://www.gartner.com/en/newsroom/press-releases/2025-04-09-gartner-predicts-by-2027-organizations-will-use-small-task-specific-ai-models-three-times-more-than-general-purpose-large-language-models | 시도하지 않음: 같은 호스트 DNS 실패가 확인돼 추가 시도 중단 |
| T3 | 2028년까지 기업 GenAI 모델의 60% 이상이 도메인 특화 | 접근불가 | 없음 | 미확인 | https://www.techtarget.com/ai/news/366620407/Generative-AI-models-like-DSLMs-outperform-LLMs-in-value | 미시도(세션 허용 호스트에 없음, 직전 실패 패턴과 동일 사유로 중단). 우선순위: 미확인 항목 |
| T4 | Gartner: 2027년까지 GenAI 솔루션의 40%가 멀티모달(2023년 1%) | 접근불가 | 없음 | 미확인 | https://www.gartner.com/en/articles/3-bold-and-actionable-predictions-for-the-future-of-genai | 미시도(www.gartner.com DNS 실패 선행) |
| T5 | Gartner AI PC 2028년 96%, 2027년 NPU 40 TOPS, 2029년 프리미엄 스마트폰 100% GenAI | 접근불가 | 없음 | 미확인 | https://www.gartner.com/en/newsroom/press-releases/2025-09-09-gartner-says-worldwide-generative-artificial-intelligence-smartphone-end-user-spending-to-total-us-dollars-298-billion-by-the-end-of-2025 | 미시도. 수치별 출처 매칭이 핵심 쟁점이므로 재실행 시 문서별로 분리 대조 필요 |
| T6 | Gartner Top Strategic Technology Trends 2026 (10개 트렌드 구성) | 접근불가 | 없음 | 미확인 | https://www.gartner.com/en/newsroom/press-releases/2025-10-20-gartner-identifies-the-top-strategic-technology-trends-for-2026 | 미시도 |
| T7 | 2028년까지 기업의 50% 이상이 AI 보안 플랫폼 사용 | 접근불가 | 없음 | 미확인 | (T6과 같은 보도자료) | 재실행 시 T6 원문에 해당 문장 존재 여부를 확인해야 함 |
| T8 | 가디언 에이전트 지출 1% 미만에서 2028년 5~7% | 접근불가 | 없음 | 미확인 | 특정 URL 없음(organized.md에 링크 불명확) | Gartner Market Guide for Guardian Agents(2026-02-25) 원문 URL부터 찾아야 함 |
| T9 | Gartner Top Strategic Technology Trends 2027 (테마·시맨틱 80%/60%) | 접근불가 | 없음 | 미확인 | https://www.gartner.com/en/newsroom/press-releases/2026-10-20-gartner-identifies-the-top-strategic-technology-trends-for-2027 | 미시도 |
| T10 | Gartner 데이터센터 전력: 2026년 565 TWh(+26%, 2025년 447 TWh), AI 최적화 서버 31%, 2027년 702 TWh | 접근불가 | 없음 | 미확인 | https://www.gartner.com/en/newsroom/press-releases/2026-06-10-gartner-says-data-center-electricity-demand-to-grow-26-percent-in-2026 | DNS 실패. 우선순위 2. 재실행 시 2027년 702 TWh 문장 존재 여부(및 2030년 값 갱신 여부)를 확인해야 함. B18은 2025년 값을 448 TWh, T10은 447 TWh로 적어 기준값 차이도 대조 대상 |
| T11 | HBM TAM 2025년 약 350억→2028년 약 1,000억 달러 등 | 접근불가 | 없음 | 미확인 | https://www.techradar.com 등 2차 매체(organized.md에 URL 없음) | 기업 IR 원문(Micron, SK hynix) URL 확보부터 필요 |
| T12 | Counterpoint: AI 서버 컴퓨트 ASIC용 HBM 수요 2028년까지 35배 | 접근불가 | 없음 | 미확인 | https://counterpointresearch.com/jp/insights/HBM-Demand-for-AI-Server-Compute-ASICs-to-Grow-35x-by-2028 | 미시도 |
| E1 | OECD: AI가 연 0.2~0.6%p MFP 증가 기여 가능 | 접근불가 | 없음 | 미확인 | https://www.oecd.org/en/about/news/speech-statements/2026/12/launch-of-the-oecd-economic-outlook-remarks-by-oecd-secretary-general-mathias-cormann.html | DNS 실패(ENOTFOUND www.oecd.org) |
| E2 | OECD 세계 성장률 2026년 3.2%, 2027·2028년 3.3% | 접근불가 | 없음 | 미확인 | (E1과 같은 문서 및 OECD Economic Outlook) | 미시도 |
| E3 | IMF WEO 3.1%(올해), 2027년 3.4% | 접근불가 | 없음 | 미확인 | https://www.nbcnewyork.com/news/national-international/imf-forecast-world-growth-risks-ai-boom-debt/6558681/?amp=1 | 재실행 시 NBC가 아니라 imf.org WEO 해당 호 원문으로 대조해야 함 |
| E4 | Goldman: 6~7% 대체(3~14%), 2.5% 위험, 생산성 약 +15%, 실업률 +0.5%p | 접근불가 | 없음 | 미확인 | https://www.goldmansachs.com/insights/articles/how-will-ai-affect-the-global-workforce | DNS 실패(ENOTFOUND www.goldmansachs.com) |
| E5 | McKinsey Superagency: $4.4조 생산성 성장 잠재력, 직원 3,613명·C레벨 238명 | 접근불가 | 없음 | 미확인 | https://www.mckinsey.com/capabilities/mckinsey-digital/our-insights/superagency-in-the-workplace-empowering-people-to-unlock-ais-full-potential-at-work | DNS 실패(ENOTFOUND www.mckinsey.com). "연간" 표현 여부는 재실행 시 확인 |
| B15 | IEA: 2030년 약 945 TWh, 연평균 약 15%, 2035년 700~1,700 TWh | 접근불가 | 없음 | 미확인 | https://www.iea.org/reports/energy-and-ai/executive-summary | DNS 실패(ENOTFOUND www.iea.org). 우선순위 3 |
| B16 | IEA: 2025년 데이터센터 전력 증가율 17%(뉴스 릴리스) vs 거의 20%(슬라이드) | 접근불가 | 없음 | 미확인 | https://iea.org/news/data-centre-electricity-use-surged-in-2025-even-with-tightening-bottlenecks-driving-a-scramble-for-solutions / https://iea.org/reports/key-questions-on-energy-and-ai/executive-summary | DNS 실패(ENOTFOUND iea.org). 두 문서의 표현 차이를 직접 대조해야 하며, 현재 17% 채택 근거는 검증되지 않음 |
| B18 | Gartner 2025-11: 2025년 448 TWh→2030년 980 TWh, AI 서버 44% | 접근불가 | 없음 | 미확인 | https://www.gartner.com/en/newsroom/press-releases/gartner-says-electricity-demand-for-data-centers-to-grow-16-percent-in-2025-and-double-by-2030 | DNS 실패. 우선순위 2 |
| B19 | Gartner 2030년 약 1,200 TWh (2차 보도) | 접근불가 | 없음 | 미확인 | (T10, B18 원문) | 재실행 시 T10(2026-06 갱신)에 2030년 상향값이 있는지로 판정 가능 |

## 판정별 건수
원문확인 0 / 수정필요 0 / 접근불가 21 / 원문모호 0
(대상: T1~T12, E1~E5, 우선순위 지정 B15·B16·B18·B19)

## 오케스트레이터에 전달할 사항
- organized.md의 기존 신뢰도 표기는 이번 검증으로 바뀌지 않습니다. "확정"은 여전히 검색 요약 수준입니다.
- 세션 네트워크 허용이 실제로 적용되지 않았습니다. 허용 후 재실행이 필요합니다.
