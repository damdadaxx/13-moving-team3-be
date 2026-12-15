---
name: pr-draft
description: 커밋 메시지, PR 제목·본문, 이슈 초안을 요청받았을 때 사용한다. 글만 작성하고 git commit·push·gh 명령은 실행하지 않는다.
---

# 커밋·PR·이슈 초안

**작성만 한다.** 커밋, push, PR·이슈 생성은 사람이 한다.

## PR

1. `git log origin/dev..HEAD`와 `git diff origin/dev...HEAD`를 읽는다.
2. `.github/PULL_REQUEST_TEMPLATE.md`를 그대로 채운다. 대상 브랜치는 `dev`.
3. 제목: `[FEAT] ...` / `[FIX] ...` / `[REFACTOR] ...` / `[CHORE] ...`
4. 관련 이슈는 `resolve #번호`. 번호를 모르면 지어내지 말고 비워 두고 묻는다.
5. 체크박스는 **실제로 확인한 것만** 체크한다. 실행하지 않은 테스트는 체크하지 않는다.
6. API 표에는 추가·변경한 엔드포인트를, 없으면 "해당 없음".
7. "리뷰어가 특히 봐줬으면 하는 부분"에는 설계 판단과 남은 한계를 적는다.

## 커밋 메시지

`feat|fix|style|test|docs|chore|refactor: 설명` (`commitlint.config.js`). 한 커밋에 한 가지 변경.

## 이슈

`.github/ISSUE_TEMPLATE/`의 양식을 쓴다. 제목 접두사와 라벨은 `AGENTS.md` 표를 따른다.
