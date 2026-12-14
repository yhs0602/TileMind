# TileMind

The first TileMind release contains 1v1 tribe matchup matrices and score charts
for **Polytopia v123**. It covers Dryland, Continents, Lakes, and Water World.

Download `TileMind-v0.1.1.zip` from the [release](https://github.com/yhs0602/TileMind/releases/tag/v0.1.1),
unzip it, and open `index.html` in a browser. The reports work offline.

| Self-play policy | 14×14 | 30×30 |
| --- | --- | --- |
| BuiltinPlus | [Report](reports/builtinplus-14.html) | [Report](reports/builtinplus-30.html) |
| E1.2 | [Report](reports/e12-14.html) | [Report](reports/e12-30.html) |
| T3 u96070 | [Report](reports/u96070-14.html) | [Experimental size adapter](reports/u96070-30.html) |
| Web Plato u8125 | [Report](reports/u8125-14.html) | — |

Each matrix describes the named policy playing itself. A win scores 1, a draw
scores 0.5, and a loss scores 0. The score rates use games with a resolved
outcome, with capped games reported separately. Coverage and seed counts appear
in each report. The BuiltinPlus 30×30 matrix uses 13 common seeds and 12,480
games, of which 7,017 reached the turn cap.

## 한국어

릴리즈 ZIP을 풀고 `index.html`을 열면 부족별·상대 부족별 승점률 그래프,
행·열 평균과 상성 표를 볼 수 있습니다. 각 페이지에서 상한율과 시드 수를
확인할 수 있습니다.

## Affiliation

TileMind is an independent fan research project. TileMind and its maintainer
are unaffiliated with Midjiwan AB, the developer and publisher of The Battle
of Polytopia. The tribe icons are from The Battle of Polytopia.

TileMind는 독립 팬 연구 프로젝트입니다. TileMind와 제작자는
The Battle of Polytopia의 개발·배급사인 Midjiwan AB와 제휴 관계가
없습니다. 부족 아이콘은 The Battle of Polytopia의 게임 이미지입니다.

## Related project

[Superhuman Polytopia Bot](https://github.com/kevinz917/superhuman-polytopia-bot)
