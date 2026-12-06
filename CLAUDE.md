# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 개요

빌드·린트·테스트 대상 코드는 없습니다. 이 저장소는 Claude Code 서브 에이전트 정의(`.claude/agents/*.md`)로 이루어진 마케팅 콘텐츠 제작 팀입니다. 사용자와는 한국어로 소통하고 산출물도 한국어로 만듭니다.

## 에이전트 파이프라인

`orchestrator`가 `researcher → organizer → extractor → (deck-builder | report-builder | social-writer)` 순서로 배정합니다. 단계 사이의 인터페이스는 파일입니다.

- `research/<날짜>_<주제>/raw-*.md` → `organized.md` → `key-points.md`
- `outputs/<날짜>_<주제>/` 에 pptx, pdf, linkedin.md, threads.md

핵심 규칙: 세 산출물 에이전트는 **`key-points.md`에 없는 수치·주장을 쓰지 않습니다.** 신뢰도가 "참고"인 항목과 "확인 한계"는 organizer부터 산출물까지 끝까지 전달돼야 합니다. 에이전트 지침을 고칠 때 이 흐름이 깨지지 않게 하세요.

## 스킬과 템플릿

- `.claude/skills/pdf`, `.claude/skills/pptx`는 Anthropic 공식 스킬을 그대로 복사한 것입니다. 수정하지 말고, 갱신이 필요하면 공식 저장소(`anthropics/skills`)에서 다시 복사합니다.
- `templates/marketing-template.pptx`는 사용자가 준 덱에서 내용을 비워 만든 뼈대입니다(16:9, 레이아웃 COVER/SECTION/BODY/CLOSING). 폰트는 전부 **Pretendard**로 지정돼 있고, 이 환경에는 Pretendard가 설치돼 있지 않아 렌더링 확인 시 대체 폰트로 보입니다.
- 소셜 규격: Threads는 글당 500자 이하, LinkedIn은 약 1,300자.
