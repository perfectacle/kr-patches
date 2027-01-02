---
name: ci
description: GitHub Actions 워크플로를 바꾸거나 CI 가 실패했을 때. 필수 체크 ci-ok, 자동 머지, 실패 대응 원칙.
---

# CI

이 스킬이 CI-01, CI-02 의 정본이다. 워크플로는 `.github/workflows/ci.yml`(롬 없이 되는 검사), `links.yml`(외부 링크 주간 점검), `retry.yml`(Renovate PR 의 첫 실패 재실행)이다. 잡 목록은 워크플로 파일을 본다.

## 절차 — CI 가 실패했을 때

1. **실패한 잡과 로그를 본다** — `gh run view <run-id> --log-failed`.
   완료: 실패 원인을 한 문장으로 말할 수 있다.
2. **로컬에서 재현한다** — 깨끗한 환경에서 같은 명령을 돌린다(`rm -rf .venv && uv sync --locked`). CI 는 Linux arm64 의 Lua 5.4·zsh 로 문법을 본다. `Check kr_patch imports` 가 실패하면 게임 스크립트가 고정한 툴킷 버전에 없는 이름을 쓰는 것이다.
   완료: 재현되거나, 로컬에서는 통과한다.
3. **원인을 고치고 같은 PR 에 push 한다**(CI-02).
   완료: 새 커밋의 `ci-ok` 가 초록.

## 규칙

### CI-01 — ci-ok 와 자동 머지

main 은 `ci-ok` 체크 통과가 필수다(저장소 ruleset). `ci-ok` 는 모든 잡을 모아 하나라도 실패·취소·skip 이면 실패한다. `needs` 결과만 보지 않고 API 로 이 실행의 모든 잡이 `success` 인지도 확인한다. 러너를 배정받지 못해 한 번도 돌지 않은 잡은 `needs` 검사를 그냥 지나간 적이 있다. 이렇게 실패하면 코드 문제가 아니니 다시 돌리면 된다. Renovate PR 은 `retry.yml` 이 한 번 다시 돌리고, 그 밖에는 `gh run rerun <run-id>` 를 쓴다. 통과한 PR 은 GitHub 자동 머지로 머지된다. Renovate 의 `rebuild-needed` PR 은 자동 머지가 꺼져 있다.

- `ci.yml` 에 `workflow_dispatch` 를 두지 않는다. 브랜치에서 수동으로 돌리면 base 와 비교하는 검사 없이 같은 커밋에 초록 `ci-ok` 가 붙는다. 다시 돌릴 때는 `gh run rerun` 을 쓴다.
- 새 잡을 추가하면 `ci-ok` 의 `needs` 에 넣는다. 빠지면 그 잡이 실패해도 머지된다.
- 자동 머지는 체크가 통과하는 순간 일어난다. PR 에 커밋을 더 올릴 계획이면 다 올린 뒤에 `gh pr merge --auto --merge` 를 건다.
- 이 저장소의 CI 는 몇 분이면 끝나서, 블로그 저장소처럼 결과를 캐시해 잡을 건너뛰는 장치는 두지 않는다. 잡이 10분을 넘기기 시작하면 그때 들인다.

### CI-02 — 실패는 원인을 고친다

검사가 실패하면 기준(검사 단계, 돌격편 대사 배치 검사의 `0 lines with problems`)을 낮추지 않고 원인을 고친다. 기준을 바꾸는 것은 측정 방식 자체가 틀렸다는 근거가 있을 때뿐이고, 그 근거를 PR 에 적는다.

- CI 는 빌드를 검사하지 못한다. 그래서 CI 가 초록이어도 빌드 결과를 바꿀 수 있는 변경은 [BUILD-01](../game-patch/SKILL.md#build-01--배포한-패치와-같은-빌드) 비교를 거쳐야 한다. Renovate 는 그런 PR 을 자동 머지하지 않는다.
- 예외: Renovate 의 Python 패치 버전·lock 유지보수 PR 은 `render-diff` 잡(macOS)이 빌드가 Pillow 로 그리는 글리프·타이틀을 base 와 PR 에서 각자의 `.venv` 로 모두 그려 비교한다(`.github/scripts/render_outputs.py`). 한 줄이라도 다르면 실패해 사람이 BUILD-01 비교를 하게 되고, 같으면 자동 머지된다. 다른 PR 에서는 이 잡이 아무것도 하지 않고 통과한다. 빌드가 Pillow 로 그리는 것을 새로 만들면 이 스크립트에도 넣는다. 빠지면 그 픽셀이 바뀌어도 자동 머지된다.

## 참고

- **외부 링크 점검**: `links.yml` 이 매주 깨진 외부 링크를 `broken-links` 이슈로 올린다. 머지 조건이 아니다.
- **보안 점검**: `zizmor` 잡이 워크플로를 검사한다. checkout 에는 `persist-credentials: false`(이 워크플로는 push 하지 않는다). `actionlint` 가 문법을 본다. `ubuntu-26.04-arm` 을 actionlint 가 아직 모르는 라벨이라 `.github/actionlint.yaml` 에 적어 두었다.
- **자동 재실행**: Renovate PR 의 CI 가 처음 실패하면 `retry.yml` 이 한 번만 다시 돌린다. 러너 미배정이나 네트워크 오류로 PR 이 멈춰 있지 않게 하려는 것이다. 두 번째도 실패하면 실제 문제로 보고 절차대로 고친다. 사람이 올린 PR 이나 다른 봇의 PR 은 다시 돌리지 않는다.
- **동시 실행 한도**: 무료 계정은 동시 20잡이다. 대기열에 오래 머물면 다른 실행과 겹친 것이다. PR 이 main 과 충돌하면 `pull_request` 워크플로가 아예 시작되지 않는다.
