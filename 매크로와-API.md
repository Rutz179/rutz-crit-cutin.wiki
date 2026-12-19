# 매크로와 API

월드가 준비되면 `game.rutzCutin`으로 쓸 수 있습니다. 이 모듈에서 `game.rutzCutin.edition`은 `"lite"`입니다.

## 컷인
| 호출 | |
|---|---|
| `play(actorOrToken, { nat20, template })` | 내 화면에 컷인. 대상이 없으면 선택한 토큰, 없으면 내 캐릭터. |
| `broadcast(actor, config, { nat20 })` | GM: 모두의 화면에 컷인. |
| `edit(actor)` | 편집기 열기. |
| `settings(tab)` | 설정 창 열기 (`"cutin"`, `"voice"`, `"landing"`). |
| `sound(preset)` | 내장 효과음 재생 (`"synth1"` …). |

컷인 막기: `Hooks.on("rutzCutinBeforePlay", data => false)` — `data`에 `message`, `actor`, `token`, `result`, `config`.

## 보이스
| 호출 | |
|---|---|
| `bark(actor, kind, { force })` | 그 캐릭터의 소리 하나를 이 컴퓨터에서 재생. `kind`는 `"attack"`, `"hurt"`, `"heavy"`, `"down"`, `"spell"`. `force: true`가 아니면 확률과 쉬는 시간이 적용됩니다. 재생했는지를 돌려줍니다. |
| `barks(actor)` | 그 캐릭터의 보이스 창 열기. |
| `barksMenu()` | 캐릭터 목록 열기. |

## 랜딩 페이지
| 호출 | |
|---|---|
| `landingEditor()` | 지금 보는 장면의 랜딩 페이지 편집기 (GM) |
| `landingSetup()` | 장면을 골라 랜딩 페이지 편집기 열기 (GM) |

예시 — 선택한 토큰의 컷인을 모두의 화면에 (GM):
```js
game.rutzCutin.broadcast(canvas.tokens.controlled[0]);
```
