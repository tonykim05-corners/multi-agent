# verify-3: organized.md 5장(규제·정책 일정) 원문 대조

- 검증일: 2026-12-06 / 대상: R1~R19 (19건)
- 접근 상황: WebFetch는 모든 호스트(eur-lex.europa.eu, lewissilkin.com, oecd.org, un.org, whitehouse.gov, bsa.org 등)에서 `getaddrinfo ENOTFOUND`로 실패했습니다. 이 세션의 WebFetch 네트워크 허용이 실제로는 적용되지 않은 것으로 보입니다.
- Bash curl로는 lewissilkin.com 두 페이지만 열었습니다(HTTP 200). 이후 다수 호스트를 일괄 curl로 가져오려던 시도는 권한 분류기가 거부해 중단했고, 우회하지 않았습니다. 따라서 열람한 원문은 Lewis Silkin 2건뿐입니다.
- 루트 도메인 응답 코드(참고): eur-lex 202(챌린지 추정), www.oecd.org 403, www.imf.org 404. 문서 본문은 열지 못했습니다.

| 항목ID | 주장 | 판정 | 원문 인용 | 발행일 | 확인한 URL | 비고 |
|---|---|---|---|---|---|---|
| R1 | AI Omnibus가 2026-07-24 관보 게재, 2026-07-27 발효 | 원문확인 | "The Digital Omnibus on AI was published in the Official Journal of the European Union on 24 July 2026 and enters into force today, 27 July 2026, three days after publication." | 2026-07-27 | https://www.lewissilkin.com/insights/2026/07/27/the-digital-omnibus-on-ai-enters-into-force-today | 발효일 "07 표기" 문제는 07-27로 해소됩니다. 같은 문서에 Regulation (EU) 2026/1744 번호, 정치합의 2026-05-07, 서명일 07-08, 이사회 승인 06-29는 없어 이 부분은 미대조입니다. Euronews, Hogan Lovells, Taylor Wessing, White & Case, Cuatrecasas, EUR-Lex는 접근불가(ENOTFOUND)입니다. 법규 번호와 서명일은 EUR-Lex 원문 확인이 필요합니다. |
| R2 | Annex III 단독 고위험 의무가 2026-08-02에서 2027-12-02로 연기("최대 시한") | 원문확인 | "defers the application date for stand-alone high-risk AI systems classified under Annex III ... from 2 August 2026 to 2 December 2027." | 2026-07-27 | 위와 동일 | 이 문서에는 "최대 시한" 표현이 없습니다. 해당 표현의 근거는 미확인이라 본문에서는 "2027-12-02로 연기"로만 쓰는 것이 안전합니다. Cuatrecasas·CMS는 접근불가입니다. |
| R3 | Annex I 규제제품 내장 고위험 AI 의무가 2027-08-02에서 2028-08-02로 연기 | 원문확인 | "For AI systems embedded in products already subject to EU sectoral safety legislation under Annex I, the deadline shifts further to 2 August 2028." | 2026-07-27 | 위와 동일 | 2028-08-02는 확인했습니다. 기존 날짜 2027-08-02는 이 문서에 명시되지 않았습니다. Gibson Dunn은 접근불가입니다. |
| R4 | Art. 50(2) 2026-08-02 이전 시판 생성형 AI는 2026-12-02까지 유예, Art. 50(1)(3)(4)는 2026-08-02 | 원문확인 | "Systems placed on the market before 2 August 2026 benefit from a short grace period, with compliance required by 2 December 2026 ... The remaining transparency obligations under Article 50, including the duty to inform users that they are interacting with an AI system, continue to apply from 2 August 2026." | 2026-07-27 | 위와 동일 | 원문은 "Art. 50(1)(3)(4)"를 항 번호로 열거하지 않고 "remaining transparency obligations"라고 씁니다. 항 번호 표기는 원문 확인이 필요합니다. CSA·Nemko·Ropes & Gray는 접근불가입니다. 유예 기한(2026-12-02)이 오늘 기준 이미 지났다는 설명은 맞습니다. |
| R5 | Omnibus로 신규 금지(비동의 성적 딥페이크, AI 생성 아동성착취물) 추가, AI Office 감독권 확대, 신규 금지 시행일 2026-12-02 | 원문모호 | "A significant addition is the prohibition on AI systems used to generate non-consensual intimate imagery, so-called \"nudifier\" applications, and child sexual abuse material (CSAM). This was introduced at the European Parliament's initiative during trilogue negotiations" | 2026-07-27 | 위와 동일 | 금지 신설은 확인했지만 시행일은 원문에 없습니다. 2026-12-02는 확인하지 못했습니다. AI Office 감독권 확대도 이 문서에 없습니다. 시행일은 EUR-Lex 원문 또는 Cuatrecasas 확인 전까지 미확인으로 유지해야 합니다. Cuatrecasas는 접근불가입니다. |
| R6 | AI Office의 GPAI 제재·집행권한이 2026-08-02 개시 | 접근불가 | (열람 못함) | - | https://www.cuatrecasas.com/en/latam/intellectual-property/art/key-aspects-ai-omnibus-regulation | WebFetch ENOTFOUND. 같은 문서의 다른 경로를 시도하지 못했습니다. |
| R7 | 트럼프 행정명령(2025-12-11): DOJ Task Force 30일, 상무부 90일, BEAD 보류, 선점 입법 | 접근불가 | (열람 못함) | - | https://www.whitehouse.gov/fact-sheets/2025/12/fact-sheet-president-donald-j-trump-ensures-a-national-policy-framework-for-artificial-intelligence/ | WebFetch ENOTFOUND(www.whitehouse.gov). Axios 미시도. |
| R8 | 백악관 AI 프레임워크 2026-03-20, 하원안 선점 3년, 상원 99-1 | 접근불가 | (열람 못함) | - | https://www.morganlewis.com/pubs/2026/03/white-house-ai-framework-puts-federal-preemption-at-the-center-of-the-debate | 호스트 미허용으로 일괄 시도하지 못했습니다. |
| R9 | 캘리포니아 SB 53, 2025-09-29 서명, 2026-01-01 시행 | 접근불가 | (열람 못함) | - | https://fpf.org/blog/californias-sb-53-the-first-frontier-ai-law-explained/ | 미시도(권한 거부 후 중단). |
| R10 | 뉴욕 RAISE Act 2027-01-01 시행, 서명일 2025-12-16 vs 12-19, 과징금 100만/300만 달러 | 접근불가 | (열람 못함) | - | https://www.cooley.com/news/insight/2026/2026-03-31-new-yorks-frontier-ai-law-gets-a-california-makeover-with-some-key-differences / https://www.dlapiper.com/en/insights/publications/2025/12/the-raise-act-new-york-joins-california-in-requiring-developer-transparency-for-large-ai-models | 서명일 충돌은 해소하지 못했습니다. 원문(주지사 서명 공문 또는 DLA Piper)을 확인해야 합니다. 기존 [참고]·미채택 판단을 유지하세요. |
| R11 | 콜로라도 SB 26-189(2026-05-14 서명)가 SB 24-205를 대체, 2027-01-01 시행, AG 단독 집행, 60일 시정 | 접근불가 | (열람 못함) | - | https://www.hklaw.com/en/insights/publications/2026/05/colorado-governor-signs-sb-189 | 2027-01-01 시행은 확인하지 못했습니다. 확정 표기의 근거가 검색 요약뿐입니다. |
| R12 | 중국 개정 사이버보안법 2026-01-01 시행, 2025-10-28 통과 | 접근불가 | (열람 못함) | - | https://china-briefing.com/news/china-ai-regulation-2026-new-laws-rules | 호스트 미시도. |
| R13 | 영국 2026-05-13 King's Speech에 AI 전담 법안 없음, 다음 King's Speech는 2027년 말 이후, 'Regulating for Growth Bill' | 원문모호 | "Whether we see a comprehensive AI Bill in the next King's Speech (which is not expected until late 2027 at the earliest, given that the current parliamentary session only commenced in May 2026) remains to be seen" | 2026-09-14 | https://www.lewissilkin.com/insights/2026/09/14/ai-judgment-day-on-the-horizon-while-uk-lawmakers-play-catch-up | "다음 King's Speech는 2027년 말 이후"는 일치합니다. 05-13 날짜, "이번 연설에 AI 법안 없음", 'Regulating for Growth Bill'은 이 문서에 없습니다. IAPP는 미시도입니다. |
| R14 | 일본 AI 추진법 2025-06-04 시행, 1차 기본계획 2025-12-23, 2차 계획 2026-07-14 | 접근불가 | (열람 못함) | - | https://www8.cao.go.jp/cstp/ai/ai_plan/aiplan_eng_20260714.pdf | 미시도. |
| R15 | UN 과학패널 예비보고서 2026-07-01, 1차 글로벌 대화 2026-07-06~07 제네바(163개국), 2차 2027-05-03~04 뉴욕 | 접근불가 | (열람 못함) | - | https://www.un.org/global-dialogue-ai-governance/en/faq | WebFetch ENOTFOUND(www.un.org). |
| R16 | OECD 히로시마 보고 프레임워크 2.0 2026-05-28 파리, G7 선언 05-29, 50개+ 기업, 2026-10-20 G7 보안 장관회의 | 접근불가 | (열람 못함) | - | https://www.oecd.org/... (OECD 보도자료), https://www.gov.uk/government/publications/g7-digital-and-technology-ministerial-declaration-29-may-2026/g7-digital-and-technology-ministerial-declaration-29-may-2026 | WebFetch ENOTFOUND(oecd.org). 루트 도메인은 curl 403이었습니다. |
| R17 | 인공지능기본법·시행령 2026-01-22 시행 | 접근불가 | (열람 못함) | - | https://www.hankyung.com/article/202601202345i | 원문(법제처·국가법령정보센터) 대조는 시도하지 못했습니다. 시행일은 확정이라 쓰였지만 이번 검증으로는 확인되지 않았습니다. |
| R18 | 과태료 계도기간 최소 1년, 종료일 미확정, 최대 3천만원 | 접근불가 | (열람 못함) | - | https://biz.sbs.co.kr/amp/article/20000271710 / https://www.khan.co.kr/article/202509172035005 | 기존 [미확인] 유지. 공식 확정 여부는 과기정통부 공지 확인이 필요합니다. |
| R19 | BSA가 제31~36조 규제 조항 유예를 요구(2025-12) | 접근불가 | (열람 못함) | - | https://www.bsa.org/files/policy-filings/kr12222025bsakraibasicenf.pdf | WebFetch ENOTFOUND(www.bsa.org). 제31~36조 요구 문구는 확인하지 못했습니다. |

## 판정별 건수
원문확인 4 (R1 발효일 부분, R2, R3, R4) / 수정필요 0 / 접근불가 13 (R6~R12, R14~R19) / 원문모호 2 (R5, R13)

## organizer 갱신 시 참고
- R1의 "2026-07-27 발효"는 Lewis Silkin 원문 인용으로 확인됐습니다. 규정 번호, 서명일(07-08), 이사회 승인일(06-29), 정치합의일(05-07)은 이번에 대조하지 못했으므로 "법률사무소 3곳 일치" 식 확정 표기는 유지하되 원문 대조 완료로 쓰지 마세요.
- R5의 신규 금지 시행일 2026-12-02는 Lewis Silkin 원문에서 근거를 찾지 못했습니다. [미확인]을 유지하세요.
- 두 건(R2 "최대 시한", R4 항 번호)은 표현 수준의 차이입니다. 본문에서 "최대 시한"은 빼는 쪽이 안전합니다.
- 나머지 13건은 네트워크 문제입니다. WebFetch가 실제로 허용되는 세션에서 다시 돌려야 합니다.
