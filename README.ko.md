# obsession (집착 루프)

[English](README.md)

큰 목표 하나를 잡고, 에이전트(Claude Code 등)가 끝날 때까지 **스스로 계속 개선**하게 하는 스킬이다.

[goal-lens](https://github.com/csm-kr/goal-lens)는 목표를 한 번 맞추고, be-ambitious(Felix Rieseberg)는 요청을 한 번 깊게 만든다. obsession 은 둘을 안에 품고 멈추지 않는 고리로 만든다. 딥러닝 학습과 같은 모양이다.

| 학습 | 집착 루프 |
|---|---|
| 손실 함수 | 사람 눈과 맞춘 판정기 + 주지표 + 고정 벤치 |
| 순전파 | 가설 하나를 실제로 실행 |
| 역전파 | 판정 → 채택·되돌림 → 스킬·스크립트·데이터·가중치에 새김 |
| 모멘텀 | 가속도(자원 1단위당 상승)를 재고 고리 자체를 고침 |
| 국소 최적 탈출 | 정체 감지 → 지렛대 사다리(프롬프트 → 절차 → 도구 → 데이터·판정기 → 가중치 학습 → 문제 재정의)로 퀀텀 점프 |

핵심 원칙:

- **한계를 미리 긋지 않는다.** "안 된다"는 의견이 아니라 1시간 이하 가능성 시험의 결과로만.
- **바깥 자원 × 우리 자산.** X·arXiv·HF·GitHub 정찰 카드에 우리 기록·사용자 선택·교정된 판정기를 합친 조합이 해자다.
- **잡음 바닥보다 큰 상승만 채택**하고, 채택한 개선은 반드시 자산에 새긴다(에이전트는 자기 가중치를 못 바꾼다).
- **깨우는 장치**(`/loop`, crontab 큐 실행기, 예약 작업)를 정해야 고리가 계속 돈다.

## 설치 (Claude Code)

```sh
git clone https://github.com/csm-kr/obsession ~/.claude/skills/obsession
```

"계속 개선", "스스로 발전", "끝까지 깎아", "한계를 뚫자", "퀀텀 점프" 같은 요청에 쓰이거나 `/obsession <목표>` 로 부른다.

## 파일

- `SKILL.md`(영어 정본) · `SKILL.ko.md`(한국어판): 절차(0 lab 읽기·깨우는 장치 → 1 목표 키우기 → 2 초점 → 3 판정기·잡음 바닥 → 4 바깥+안쪽 탐색 → 5 한 바퀴 → 6 정체와 퀀텀 점프 → 7 메타 개선 → 8 하루 리듬)
- `templates/`(영어) · `templates/ko/`(한국어): lab 폴더 견본 — `GOAL.md`, `scoreboard.csv`, `cards.md`(정찰 카드), `ledger.md`(바퀴 장부), `daily.md`
- `references/explore.md`: 바깥을 뒤지는 도구
- `references/example-film-lab.md`: 원래 사례(로컬 영화 연구소)

## 라이선스

MIT. `LICENSE` 파일을 본다.
