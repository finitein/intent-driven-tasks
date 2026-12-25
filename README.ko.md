# Intent-Driven Tasks

[English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

**고민할 때는 함께 생각하고, 결정하면 실행합니다. 방향이 바뀌어도 여전히 중요한 약속은 지킵니다.**

> “나무집 단골손님께 드릴 손글씨 카드를 써 줘. 따뜻하게, 홍보 문구는 빼고.”
>
> “문자로 보내면 어떨까?”
>
> “문자로 하자. 남길 7번지로 이전했다고도 알려 줘.”

두 번째 말은 의견을 묻는 질문입니다. 세 번째 말에서 형식이 정해졌습니다. 받는 사람과 홍보 문구를 넣지 않기로 한 결정은 그대로입니다.

> 나무집입니다. 남길 7번지로 이사했어요. 자리는 옮겼지만 손님과 나누던 이야기가 자주 생각납니다. 늘 고맙습니다.

Intent-Driven Tasks(IDT)는 조사, 글쓰기, 기획, 소프트웨어 개발과 여러 분야를 아우르는 작업에 독립적으로 사용할 수 있는 Markdown 스킬입니다. 수정이나 인수인계가 반복될 때 어떤 결정이 여전히 유효한지 파악하도록 돕습니다. 본문은 중국어, 검색용 설명은 영어와 중국어로 작성했으며 사용자의 언어로 답합니다.

## 필요할 때 사용하기

에이전트에게 설치를 요청하세요.

```text
https://github.com/finitein/intent-driven-tasks 를 개인 스킬로 설치해 줘.
전역 지침과 기존 로컬 수정 사항은 유지하고 새 세션에서 스킬이 인식되는지 확인해 줘.
```

직접 설치하려면 환경에 맞는 명령을 골라 아직 사용하지 않는 디렉터리에 복제하세요.

```sh
# Codex
git clone https://github.com/finitein/intent-driven-tasks.git ~/.agents/skills/intent-driven-tasks

# Claude Code
git clone https://github.com/finitein/intent-driven-tasks.git ~/.claude/skills/intent-driven-tasks
```

새 세션에서 Codex는 `$intent-driven-tasks`, Claude Code는 `/intent-driven-tasks` 뒤에 요청을 입력하세요. 자동 선택 여부는 도구에 따라 다릅니다. 다른 에이전트는 폴더 구조를 유지한 채 [SKILL.md](SKILL.md)부터 읽으면 됩니다.

## 중간에 방향 바꾸기

위의 세 문장을 한 번에 하나씩 보내 보세요. 두 번째 요청에서는 함께 고민하고 세 번째 요청에서는 앞선 결정을 반영한 초안을 쓰는지 확인하세요. 실제 발송에는 별도 승인이 필요합니다.

인수인계를 시험하려면 새 세션에 세 문장과 “카드 인쇄하기”라는 예전 메모를 함께 건네세요. 어느 쪽을 준비하는지 살펴보세요. 작업을 재개하려면 원래 결정이나 이를 담은 인수인계 자료가 필요합니다.

## 사용 방식 선택하기

- **필요할 때만** · 설치만 하면 됩니다. 간단한 요청은 바로 처리하며 필요에 따라 [탐색](references/intent.md), [실행](references/delivery.md), [원인 분석](references/diagnosis.md), [검증](references/acceptance.md)을 참고합니다.
- **[Intent-Driven Development](https://github.com/finitein/intent-driven-development)와 함께 사용** · 소프트웨어 개발에만 집중할 때는 IDD, 여러 분야를 아우르거나 다른 일을 할 때는 IDT를 권장합니다. 둘 다 독립적으로 작동합니다. 하나를 지정하면 계획이 중복되는 일을 줄일 수 있습니다.
- **개인 기본값으로 설정** · 원하는 경우 현재 적용되는 개인 지침(일반적으로 `~/.codex/AGENTS.md` 또는 `~/.claude/CLAUDE.md`)에 아래 단락을 추가하세요. 기존 설정은 유지하고 원래대로 돌아갈 때는 이 단락만 삭제하세요.

> 목표가 불분명할 때는 함께 탐색하고 결정하면 허용한 범위에서 실행하세요. 방향을 바꿀 때는 여전히 유효한 결정을 유지하세요. 간단한 요청은 바로 처리하세요. 탐색, 반복 수정, 결과 평가가 필요할 때 intent-driven-tasks를 사용하세요. 같은 목표를 이미 담당하는 전문 스킬이 있으면 그 작업을 이어 가세요.

[Intent-Driven Development](https://github.com/finitein/intent-driven-development) 기반 · [기여자 안내](AGENTS.md) · [MITNC-1.1 · 소스 공개](LICENSE)
