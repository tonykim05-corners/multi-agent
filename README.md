# multi-agent

마케팅 콘텐츠를 만드는 에이전트 팀입니다. 오케스트레이터가 일을 나누고, 서브 에이전트가 자료를 조사·정리·요약한 뒤, 슬라이드(PPTX)·보고서(PDF)·SNS 게시글(LinkedIn, Threads)로 만듭니다.

## 흐름

```
요청(주제·대상·채널) → orchestrator
  1. researcher  웹 리서치, 출처 URL·날짜 포함 원자료   (병렬 가능)
  2. organizer   중복 제거·분류·출처 교차 확인·확인 한계
  3. verifier    출처 원문을 열어 수치·날짜 대조 → organizer가 등급 갱신   (병렬 가능)
  4. extractor   핵심 메시지 3~5개·보조 수치·훅 → key-points.md
  5. deck-builder / report-builder / social-writer      (병렬)
       pptx          pdf          linkedin.md · threads.md
```

모든 산출물은 `key-points.md` 하나에서 만들어 메시지가 서로 어긋나지 않게 합니다.

## 폴더 구조

```
.claude/agents/   서브 에이전트 정의 8종
fonts/            Pretendard OTF 5종 (ExtraLight, Light, Bold, ExtraBold, Black)
.claude/skills/   Anthropic 공식 스킬 pdf, pptx (Apache-2.0)
templates/        marketing-template.pptx (16:9, Pretendard)
research/         단계별 중간 산출물 (주제별 폴더)
outputs/          최종 결과물 (주제별 폴더)
```

## 시작하기

Claude Code에서 이 폴더를 열고 오케스트레이터에게 요청합니다.

```
orchestrator 에이전트로 "2027 AI 트렌드"에 대해 pptx, pdf, 링크드인, 스레드 글을 만들어줘.
대상: 공공 부문 제안 담당자
```

주제, 대상, 원하는 산출물을 적을수록 좋습니다. 생략한 항목은 오케스트레이터가 기본값으로 채우고 최종 보고에 적습니다.

## PPTX 형식

- 템플릿: `templates/marketing-template.pptx` (표지 / 섹션 / 본문 / 출처·확인 한계 / 마무리)
- 폰트: **Pretendard** (`fonts/`에 포함). PPTX는 폰트를 포함하지 않으므로, 열어보는 PC에 Pretendard를 설치해야 의도한 모습으로 보입니다. 설치하지 않으면 다른 폰트로 대체됩니다. Regular·Medium·SemiBold 파일은 없어 Light/Bold 위주로 보입니다. PDF에는 폰트를 임베드합니다.
- 색상: 주색 `#1B64CF`, 보조 `#189AF7`, 연한 배경 `#EEF4FC`, 본문 `#374151`

## 소셜 게시글 규격

- LinkedIn: 첫 줄 훅, 핵심 3~5개, 질문 또는 CTA, 해시태그, 약 1,300자
- Threads: 연결 게시글, 글당 500자 이하, `[1/N]` 번호

## 라이선스

`.claude/skills/pdf`, `.claude/skills/pptx`는 Anthropic 공식 스킬이며 각 폴더의 `LICENSE.txt`(Apache-2.0)를 따릅니다. `fonts/`의 Pretendard는 SIL Open Font License 1.1입니다. 이 저장소의 나머지 라이선스는 아직 정하지 않았습니다.
