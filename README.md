**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# AI로 풀어보는 게임 시리즈

연구실 식구 하루·시아·모아가 플레이어로 나서서 게임을 직접 풀어 보고, AI가 같은 게임을 어떻게 푸는지 따라가는 연구실 해설 시리즈입니다.

- 시리즈 목차: https://adminmrobo.github.io/ai_game_lab/
- 글: 안상선 ((주)M-Robo 대표) · [저자 소개](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 편 | 게임 | 주제 | 페이지 |
|---|---|---|---|
| ① | 스도쿠 | AI는 스도쿠를 어떻게 풀까? — 에너지 모델(그릇 만들기·공 굴리기) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | 대항해시대 4 코인 게임 | AI는 필승법을 어떻게 찾을까? — 뒤에서부터 따지기(게임 나무)·스스로 두며 배우기(Q 학습)·모든 수 찾기(넓이 우선 탐색) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | 대항해시대 2 다이스 | AI는 확률로 어떻게 고를까? — 모든 경우 세기(경우의 수)·굴려 보며 어림하기(몬테카를로) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | 대항해시대 2 블랙잭 | AI는 받을지 설지 어떻게 정할까? — 딜러 따지기·기댓값 표(벨만)·해 보고 평균 내기(몬테카를로 학습) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | 슬라임 레이스(리니지 슬라임 경주장 각색) | 강화학습은 모르는 확률을 어떻게 배울까? — 탐험과 활용(ε-탐욕)·덤 주기(UCB)·상태 보고 고르기(맥락 밴딧) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | 미로 | 준비 중 | — |

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 폴더
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## 빌드와 검산
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① 스도쿠 — 구성
| 단계 | 내용 | 직접 해 보기 |
|---|---|---|
| 1 | 스도쿠는 어떤 게임일까 | 4×4 연습판, 9×9 쉬움·보통 |
| 2 | 벌점 세기 | 벌점 돋보기 |
| 3 | 그릇 모양으로 만들기 | 빈자리 2~6개 판의 모든 답안을 벌점 높이로 세우기 |
| 4 | 왜 "에너지"인가 | 공 놓아 보기 |
| 5 | 그릇 빚기(학습) | 벌점표 배우기 |
| 6 | 공 굴리기(추론) | 흔들기 조절, AI 판단 코너 |
| 레이스 | 하루 0 · 시아 0.45 · 모아 0.9 | 예측, 레이스, 10판씩 돌려 보기 |

바탕 논문: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

검산(씨앗 고정 40판): 하루 40판 모두 작은 웅덩이에 갇힘 · 시아 40/40 성공(평균 959걸음) · 모아 0/40

## ② 대항해시대 4 코인 게임 — 구성
| 단계 | 내용 | 직접 해 보기 |
|---|---|---|
| 1 | 동전 게임 두 가지(동전 1개 남기기·동전 옮기기) | — |
| 2 | 주판봇과 동전 1개 남기기 | 시작 개수·선공 고르기, 하루의 귀띔 |
| 3 | 뒤에서부터 따지기(게임 나무) | 1~25개 승패 표, AI 판단 코너(선공이 무조건 유리?) |
| 4 | 스스로 두며 배우기(Q 학습) | 점수표 1~1000판, 주판봇과 100판 |
| 5 | 동전 옮기기 — 모든 수 찾기(넓이 우선 탐색) | 직접 옮기기, 수별 배치, 공략글 검산 |
| 대결 | 하루 10판 · 시아 100판 · 모아 1000판으로 기른 AI 대 주판봇 | 예측, 대결 |

검산: 지는 자리 1, 5, 9, 13, 17, 21, 25 · 주판봇 상대 평균 승리(씨앗 10개) 10판 16 / 100판 90 / 300판 이상 100 · 동전 옮기기 배치 10가지, 최단 2수 · 검색 요약의 다섯 수 풀이는 2수째 헛수, 4수째에 이미 은은금금금.

원작 게임 그림·인물 그림은 쓰지 않았습니다(규칙만 설명). 픽셀아트 지시문: `COVER_PROMPTS_ai_game_coin.md`

## ③ 대항해시대 2 다이스 — 구성
| 단계 | 내용 | 직접 해 보기 |
|---|---|---|
| 1 | 주사위 다섯 개 포커(세 사람, 한 번 다시 굴리기), 족보 표 | — |
| 2 | 술집 탁자의 세 사람 | 주판봇·초파리와 겨루기, 하루의 귀띔(정확한 이길 확률) |
| 3 | 모든 경우 세기 | 7,776가지 세기, AI 판단 코너(족보는 귀한 순서?) |
| 4 | 다시 굴릴 주사위 고르기(완전 열거) | 상황별 남기기마다 이길 확률 |
| 5 | 굴려 보며 어림하기(몬테카를로) | 10·100·1,000번씩 굴려 정답선과 비교 |
| 대결 | 감 · 30번 · 300번 · 모든 경우 세기 | 같은 200판, 기대 승률 |

검산(씨앗 고정 1,500판, 기대 승률): 감 33.4% · 30번 33.2% · 300번 35.4% · 모든 경우 세기 35.7%. 첫 굴림 족보 경우 수 6·150·300·240·1,200·1,800·3,600·480(스트레이트 < 풀하우스, 노페어 < 원페어).

## ④ 대항해시대 2 블랙잭 — 구성
| 단계 | 내용 | 직접 해 보기 |
|---|---|---|
| 1 | 받기·서기만 쓰는 블랙잭(딜러 17에서 서기, 무한 덱) | — |
| 2 | 딜러 주판봇과 한 판 | 하루의 귀띔(두 기댓값) |
| 3 | 딜러 따지기 | 딜러 카드별 최종 결과 분포 |
| 4 | 기댓값 표(벨만) | 받기·서기 표, AI 판단 코너(16이면 무조건 서기?) |
| 5 | 해 보고 평균 내기(몬테카를로 학습, 탐험 시작) | 1천·1만·10만 판 학습, 정답 표와 비교 |
| 대결 | 딜러 흉내 · 절대 안 터지기 · 배운 표 | 같은 카드 2만 판, 누적 칩 그래프 |

검산: 딜러 6일 때 터질 확률 42.3% · 한 판 평균 가장 좋은 표 −2.42%, 딜러 흉내 −5.67%, 안 터지기 −9.07% · 10만 판 학습 표 정답 일치 192/200(씨앗 5개 평균).

## ⑤ 슬라임 레이스 — 구성
| 단계 | 내용 | 직접 해 보기 |
|---|---|---|
| 1 | 연구실 슬라임 경주장(5마리, 상태, 고정 배당), 다중 슬롯머신 문제 | — |
| 2 | 직접 응원하기 | 경주 화면, 하루의 기록표 |
| 3 | 탐험과 활용(ε-탐욕) | ε 0·0.1·0.3, 진짜 몫 열어 보기, AI 판단 코너(인기 슬라임만?) |
| 4 | 덤 주기(UCB) | 세 방법 × 20번 × 1,000번 경주 |
| 5 | 상태 보고 고르기(맥락 밴딧) | (슬라임 × 상태) 15가지 평균 |
| 대결 | 말랑이만 · ε-탐욕 · 상태 보고 | 같은 1,000번 경주, 쿠키 수지 그래프 |

검산(20만 번 경주): 돌려받는 몫 말랑이 0.83 · 몽글이 1.06(유일하게 1 초과) · 1,000번으로 몽글이 찾음 UCB 14/20, ε-탐욕 9/20, 탐험 없음 4/20 · 쿠키 수지 상태 보기 +202, 말랑이만 −157.

원작 게임 그림·인물(③④ KOEI 「대항해시대 2」, ⑤ 엔씨소프트 「리니지」의 슬라임·NPC)은 쓰지 않았습니다(규칙·틀만 설명, 돈 대신 연습 칩·쿠키). 그림은 Genspark로 만든 픽셀아트(표지·배경·스프라이트·결과 장면, `build/import_art.py`로 WebP 변환), 그림 지시문: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## 고친 내역
- v1.7 (2026-11-27): ③·④·⑤ 픽셀아트 반영 — 표지·목차 썸네일, 다이스 탁자·주사위 그림, 블랙잭 카드 탁자·딜러 주판봇 표정·카드 뒷면, 슬라임 경주장(그림에 맞춰 레인·결승선 배치)·슬라임 다섯 마리(뛰기 그림 포함), 세 편 결과 장면(build/game.js의 결과 덮개). 휴대폰 화면 탁자 배치 정리. 매표소 그림은 격자 무늬 문제로 보류.
- v1.6 (2026-11-27): ③ 대항해시대 2 다이스 · ④ 대항해시대 2 블랙잭 · ⑤ 슬라임 레이스(강화학습) 추가, 목차 카드 3장(미로는 ⑥ 준비 중), 효과음(주사위·카드·슬라임·출발), 공통 build/game.js·game.css·kgcommon.py, 검산 code/check_dice·blackjack·slime.js, Genspark 그림 지시문 3종. 임시 표지는 그림이 오면 자동 전환.
- v1.5 (2026-11-22): 쉬운 설명판(ai-lab-extend) — ①·② 조수 수식 상자 6개를 '말로 하면 → 그림으로 보기 → 숫자로 한 번 → 수식으로 쓰면(접기)' 순서로 다시 씀. 화면에 바로 보이는 수식 표시 ① 36→3곳, ② 23→2곳(판 크기 표기 제외, code/formula_count.py). 30초 복습·그릇 단계의 계산식을 말로 바꿈. 퀴즈 수·지식 색인 노드 수는 그대로.
- v1.4 (2026-11-21): 효과음 추가(build/sfx.js, 음원 파일 없이 Web Audio로 생성) — ② 동전 짤랑·주판봇 생각/당황·동전 미끄러짐·성공·승리 팡파르·처절한 게임오버, ① 숫자 놓기·규칙 어김 버저·완성 팡파르·레이스 결과. 효과음 켜기/끄기 단추(브라우저에 기억).
- v1.3 (2026-11-21): ② 코인 게임 픽셀아트 반영 — 표지, 동전 1개 남기기 게임 화면(항구 술집·주판봇·대화창·플레이어 하루/시아/모아 고르기·결과 장면), 동전 옮기기 탁자 화면(금화·은화가 미끄러져 이동), 목차 카드 썸네일.
- v1.2 (2026-11-21): ① 스도쿠 픽셀아트 표지·장면 2장(그릇 만들기, 레이스) 반영, 목차 카드 썸네일 교체.
- v1.1 (2026-11-21): ② 대항해시대 4 코인 게임 추가, 목차 ③ 미로(준비 중)로 이동, ① 정리 끝에 ② 링크. 공통 해설 상자 스타일을 build/page.css로 분리.
- v1.0 (2026-11-21): 시리즈 목차와 ① 스도쿠 첫 공개.

---

<a id="en"></a>

# AI Game Series

A lab commentary series where lab family members Haru, Sia, and Moa play the games themselves, and then follow how the AI plays the same games.

- Series table of contents: https://adminmrobo.github.io/ai_game_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Episode | Game | Topic | Page |
|---|---|---|---|
| ① | Sudoku | How does AI solve Sudoku? — energy models (building a bowl, rolling a ball) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | Age of Sail 4 coin game | How does AI find a winning strategy? — working backward (game tree), learning by self-play (Q-learning), finding all moves (breadth-first search) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | Age of Sail 2 Dice | How does AI choose with probability? — counting all cases (combinatorics), estimating by rolling (Monte Carlo) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | Age of Sail 2 Blackjack | How does AI decide whether to hit or stand? — working out the dealer, a value table (Bellman), trying and averaging (Monte Carlo learning) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | Slime Race (adapted from the Lineage slime racetrack) | How does reinforcement learning learn unknown probabilities? — exploring vs. using (ε-greedy), giving bonuses (UCB), choosing while seeing the state (contextual bandits) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | Maze | Coming soon | — |

## Language

This series is available in the Korean original and six translated versions.

- How to choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your chosen language is remembered by the browser.
- Automatic switching: on a first visit to the Korean page, if the browser language is supported it moves to that language version. Opening a translated address keeps it as is.
- Add `?lang=en` (for example) to the end of the address to open that language directly.
- Language files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Folder
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## Build and check
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① Sudoku — overview
| Step | Content | Try it yourself |
|---|---|---|
| 1 | What kind of game is Sudoku? | 4×4 practice board, 9×9 easy and normal |
| 2 | Counting penalties | Penalty magnifier |
| 3 | Building the bowl shape | Standing all answers of the 2–6 empty-cell board on the penalty height |
| 4 | Why "energy"? | Drop the ball |
| 5 | Building the bowl (learning) | Learning the penalty table |
| 6 | Rolling the ball (inference) | Shaking control, AI judgment corner |
| Race | Haru 0 · Sia 0.45 · Moa 0.9 | Predict, race, run 10 rounds each |

Source paper: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

Check run (40 rounds with fixed seed): Haru 40/40 stuck in a small dip · Sia 40/40 success (average 959 steps) · Moa 0/40

## ② Age of Sail 4 coin game — overview
| Step | Content | Try it yourself |
|---|---|---|
| 1 | Two coin games (leaving one coin, moving coins) | — |
| 2 | AbaBot and the 1-coin-left game | Choosing starting count and who goes first, Haru's tip |
| 3 | Working backward (game tree) | Win/lose table for 1–25 coins, AI judgment corner (does going first always win?) |
| 4 | Learning by playing itself (Q-learning) | Score table for 1–1000 rounds, 100 rounds vs. AbaBot |
| 5 | Moving coins — finding all moves (breadth-first search) | Moving directly, placement by move, strategy guide check |
| Showdown | AIs trained by Haru 10 rounds · Sia 100 rounds · Moa 1000 rounds vs. AbaBot | Predict, showdown |

Check: losing positions 1, 5, 9, 13, 17, 21, 25 · average wins vs. AbaBot (10 seeds) 10 rounds 16 / 100 rounds 90 / 300+ rounds 100 · 10 placements of moving coins, shortest 2 moves · the five-move solution in the search summary wastes a move at move 2 and is already gold-silver-gold-gold-gold by move 4.

The original game's art and character images were not used (only the rules are explained). Pixel-art prompt: `COVER_PROMPTS_ai_game_coin.md`

## ③ Daewohaehae 2 Dice — structure
| Step | Content | Try it yourself |
|---|---|---|
| 1 | Five-dice poker (three players, one re-roll), hand-ranking table | — |
| 2 | The three people at the table | Play against AbaBot and the Fruit Fly; Haru's tip (exact win probability) |
| 3 | Count all outcomes | Counting 7,776 outcomes, the AI judgment corner (is the hand ranking in order of rarity?) |
| 4 | Choosing which dice to re-roll (full enumeration) | Win probability for each keep choice in each situation |
| 5 | Estimate by rolling (Monte Carlo) | Rolling 10, 100, and 1,000 times each and comparing with the exact line |
| Showdown | Guess · 30 times · 300 times · count all outcomes | The same 200 games, expected win rate |

Check (fixed seed, 1,500 games, expected win rate): gut feeling 33.4% · 30 times 33.2% · 300 times 35.4% · counting every case 35.7%. First-roll hand category counts: 6·150·300·240·1,200·1,800·3,600·480 (straight < full house, no pair < one pair).

## ④ Daewohaehae 2 Blackjack — structure
| Step | Content | Try it yourself |
|---|---|---|
| 1 | Blackjack with only hit and stand (dealer stands on 17, infinite deck) | — |
| 2 | One hand against the dealer AbaBot | Haru's tip (two expected values) |
| 3 | Checking the dealer | Final-result distribution by dealer card |
| 4 | Expected-value table (Bellman) | Hit/stand table, AI verdict corner (always stand on 16?) |
| 5 | Play, then average (Monte Carlo learning, exploration starts) | Learn from 1,000, 10,000, and 100,000 games; compare with the answer table |
| Showdown | Imitating the dealer · never busting · the learned table | 20,000 hands of the same cards, cumulative-chip graph |

Check: busting chance when dealer shows 6 is 42.3% · best table average per hand −2.42%, dealer imitation −5.67%, never bust −9.07% · table learned from 100,000 games matches the answer in 192/200 (average over 5 seeds).

## ⑤ Slime Race — structure
| Step | Content | Try it yourself |
|---|---|---|
| 1 | Lab slime racetrack (5 slimes, status, fixed payouts), multi-armed bandit problem | — |
| 2 | Cheer yourself | Race screen, Haru's record sheet |
| 3 | Exploration and exploitation (ε-greedy) | ε 0 · 0.1 · 0.3, reveal true shares, AI verdict corner (only the popular slime?) |
| 4 | Bonus for uncertainty (UCB) | Three methods × 20 times × 1,000 runs |
| 5 | Choose by looking at the status (contextual bandit) | Average over 15 cases (slime × status) |
| Showdown | Only Malang · ε-greedy · status-aware | Cookie balance graph over the same 1,000 runs |

Check (200,000 runs): returned share Mallang 0.83 · Mongle 1.06 (the only one above 1) · found Mongle in 1,000 runs UCB 14/20, ε-greedy 9/20, no exploring 4/20 · cookie balance state-watching +202, Mallang only −157.

The original game's art and characters (③④ KOEI's 'Daewohaehae 2', ⑤ NCSOFT's 'Lineage' slimes and NPCs) were not used (only the rules and framework are explained, with practice chips and cookies instead of money). The art is pixel art made with Genspark (cover, backgrounds, sprites, result scenes, converted to WebP with `build/import_art.py`). Art prompts: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## Revision notes
- v1.7 (2026-11-27): ③④⑤ pixel art added — cover and contents thumbnails, dice table and dice art, blackjack card table, dealer AbaBot expressions, card backs, slime racetrack (lanes and finish line laid out to match the art), five slimes (including jumping frames), result scenes for the three games (result covers in build/game.js). Tidied the table layout for phone screens. The ticket-booth art is on hold due to a grid-pattern problem.
- v1.6 (2026-11-27): added ③ Daewohaehae 2 Dice · ④ Daewohaehae 2 Blackjack · ⑤ Slime Race (reinforcement learning), contents cards for 3 games (the maze is ⑥, in preparation), sound effects (dice, cards, slime, start), shared build/game.js · game.css · kgcommon.py, checks code/check_dice · blackjack · slime.js, three Genspark art prompts. Placeholder covers switch automatically when the art arrives.
- v1.5 (2026-11-22): plain-language edition (ai-lab-extend) — the six assistant formula boxes in ① and ② are rewritten in the order 'say it in words → see it as a picture → try the numbers → write the formula (collapsed)'. Formulas shown directly on screen: ① 36 → 3 places, ② 23 → 2 places (excluding the board-size notes, code/formula_count.py). The calculations in the 30-second review and bowl steps were turned into words. Quiz count and knowledge-index node count unchanged.
- v1.4 (2026-11-21): sound effects added (build/sfx.js, generated with Web Audio, no audio files) — ② coin clink, AbaBot thinking/panic, coin slide, success, victory fanfare, dramatic game over; ① number placement, rule-violation buzzer, completion fanfare, race results. Sound on/off button (remembered in the browser).
- v1.3 (2026-11-21): ② Added pixel art to the coin game — cover, the one-coin-left game screen (harbor tavern, AbaBot, dialogue box, choosing Haru/Sia/Moa as player, result scene), the coin-moving table screen (gold and silver coins sliding), and the index card thumbnail.
- v1.2 (2026-11-21): ① Added pixel-art Sudoku cover and two scenes (making a bowl, the race) and replaced the index card thumbnail.
- v1.1 (2026-11-21): ② Added the Age of Sail 4 coin game; moved ③ Maze (in preparation) in the index; added a ② link at the end of ①. Moved the shared commentary box style into build/page.css.
- v1.0 (2026-11-21): Series index and the first release of ① Sudoku.

---

<a id="zh"></a>

# 用 AI 玩游戏系列

这是一个实验室讲解系列：实验室成员 Haru、Sia、Moa 作为玩家亲自试玩游戏，并跟着看 AI 如何玩同一个游戏。

- 系列目录：https://adminmrobo.github.io/ai_game_lab/index.zh.html
- 作者：安尚善（(株)M-Robo CEO） · [作者介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 篇 | 游戏 | 主题 | 页面 |
|---|---|---|---|
| ① | 数独 | AI 是怎样解数独的？— 能量模型（造碗、滚球） | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | 大航海时代 4 硬币游戏 | AI 怎样找到必胜法？— 从后往前推（博弈树）、自己下棋学习（Q 学习）、找出所有走法（广度优先搜索） | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | 大航海时代 2 骰子 | AI 怎样用概率做选择？— 数完所有情况（组合数）、掷着估计（蒙特卡洛） | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | 大航海时代 2 二十一点 | AI 怎样决定要不要拿牌？— 看庄家、期望值表（贝尔曼）、玩过后取平均（蒙特卡洛学习） | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | 史莱姆赛跑（改编自天堂史莱姆赛场） | 强化学习怎样学习未知的概率？— 探索与利用（ε-贪心）、给奖励（UCB）、看状态再选（上下文赌博机） | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | 迷宫 | 筹备中 | — |

## 语言

本系列有韩文原版和 6 种外文版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是支持的语言，会切换到对应语言版。若通过译文网址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 文件夹
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## 构建与校验
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① 数独 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 数独是怎样的游戏 | 4×4 练习板，9×9 简单·普通 |
| 2 | 数罚分 | 罚分放大镜 |
| 3 | 做成碗的形状 | 把 2～6 个空格的所有答案按罚分高度排成碗 |
| 4 | 为什么叫“能量” | 放球试试 |
| 5 | 造碗（学习） | 学习罚分表 |
| 6 | 滚球（推理） | 调节摇晃，AI 判断角 |
| 赛跑 | Haru 0 · Sia 0.45 · Moa 0.9 | 预测、赛跑、各跑 10 局看看 |

基础论文：Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

校验（固定种子 40 局）：Haru 40 局全部困在小洼地 · Sia 40/40 成功（平均 959 步） · Moa 0/40

## ② 大航海时代 4 硬币游戏 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 两种硬币游戏（留下 1 枚硬币·移动硬币） | — |
| 2 | 算盘宝与留下 1 枚硬币 | 设定起始数量、选择先手，Haru 的提示 |
| 3 | 从后往前推（博弈树） | 1～25 枚的胜负表，AI 判断角（先手一定有利？） |
| 4 | 自己下棋学习（Q 学习） | 1～1000 局的得分表，与算盘宝下 100 局 |
| 5 | 移动硬币 — 找出所有走法（广度优先搜索） | 亲手移动、各走法的布局、攻略文章校验 |
| 对决 | 用 Haru 10 局·Sia 100 局·Moa 1000 局培养的 AI 对战算盘宝 | 预测、对决 |

校验：输的位置 1, 5, 9, 13, 17, 21, 25 · 与算盘宝对战的平均胜利（10 个种子）10 局 16 / 100 局 90 / 300 局以上 100 · 移动硬币布局 10 种，最短 2 步 · 搜索摘要中的五步解法中第 2 步是废棋，第 4 步已经是银银金金金。

没有使用原作游戏的画面和人物图（只说明规则）。像素画提示词：`COVER_PROMPTS_ai_game_coin.md`

## ③ 大航海时代 2 骰子 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 五颗骰子扑克（三位玩家，可重掷一次），牌型表 | — |
| 2 | 酒馆桌上的三个人 | 与算盘宝和果蝇对战，Haru 的提示（精确获胜概率） |
| 3 | 数完所有情况 | 数出7,776种，AI判断角（牌型按珍贵顺序？） |
| 4 | 选择重掷的骰子（完全枚举） | 各局面保留时的获胜概率 |
| 5 | 掷着估计（蒙特卡洛） | 各掷10·100·1,000次与正确线比较 |
| 对决 | 感觉 · 30 次 · 300 次 · 数完所有情况 | 同样 200 局，期望胜率 |

验算（固定种子1,500局，期望胜率）：凭感觉33.4% · 30次33.2% · 300次35.4% · 全部计数35.7%。首掷牌型情况数 6·150·300·240·1,200·1,800·3,600·480（顺子 < 葫芦，无对子 < 一对）。

## ④ 大航海时代 2 二十一点 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 只有要牌与停牌的二十一点（庄家 17 停牌，无限牌组） | — |
| 2 | 与庄家算盘宝玩一局 | Haru 的提示（两种期望值） |
| 3 | 看庄家 | 各庄家明牌下的最终结果分布 |
| 4 | 期望值表（贝尔曼） | 要牌·停牌表，AI 判断角（16 点一定停牌？） |
| 5 | 玩过后取平均（蒙特卡洛学习，开始探索） | 学习 1 千、1 万、10 万局，与正确答案表比较 |
| 对决 | 模仿庄家 · 绝不爆牌 · 学会的表 | 同样 2 万局，累计筹码图 |

校验：庄家明牌 6 时爆牌概率 42.3% · 每局平均最好的表 −2.42%，模仿庄家 −5.67%，绝不爆牌 −9.07% · 10 万局学习的表与正确答案一致 192/200（5 个种子平均）。

## ⑤ 史莱姆赛跑 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 研究室史莱姆赛场（5 只、状态、固定赔率），多臂老虎机问题 | — |
| 2 | 亲自加油 | 比赛画面，Haru 的记录表 |
| 3 | 探索与利用（ε-贪心） | ε 0·0.1·0.3，打开真实份额，AI 判断角（只选人气最高的？） |
| 4 | 给奖励（UCB） | 三种方法 × 20次 × 1,000场比赛 |
| 5 | 看状态再选（上下文赌博机） | （史莱姆 × 状态）15 种的平均 |
| 对决 | 只选 Mallang · ε-贪心 · 看状态选择 | 同一1,000场比赛，饼干收支图 |

验算（20万场比赛）：返还份额 软糖 0.83 · 萌萌 1.06（唯一超过1）· 1,000次找到萌萌 UCB 14/20，ε-贪心 9/20，无探索 4/20 · 饼干收支 看状态 +202，软糖只押 −157。

没有使用原作游戏的画面和人物（③④ KOEI《大航海时代 2》，⑤ NC SOFT《天堂》的史莱姆和 NPC）（只说明规则与框架，用练习筹码与饼干代替金钱）。画面是用 Genspark 制作的像素画（封面·背景·精灵·结果场景，通过 `build/import_art.py` 转换为 WebP），画面提示词：`COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## 修改内容
- v1.7（2026-11-27）：③·④·⑤ 加入像素画——封面与目录缩略图，骰子桌与骰子图，二十一点牌桌·庄家算盘宝表情·牌背，史莱姆赛场（按画面调整赛道和终点线位置）·五只史莱姆（含跳跃画面），三篇结果场景（build/game.js 的结果遮罩）。整理手机屏幕的桌面布局。售票处画面因网格图案问题暂缓。
- v1.6（2026-11-27）：新增 ③ 大航海时代 2 骰子 · ④ 大航海时代 2 二十一点 · ⑤ 史莱姆赛跑（强化学习），目录卡片增至 3 张（迷宫为 ⑥ 筹备中），音效（骰子、卡牌、史莱姆、起跑），公共 build/game.js·game.css·kgcommon.py，校验 code/check_dice·blackjack·slime.js，Genspark 画面提示词 3 份。临时封面在画面完成后自动切换。
- v1.5（2026-11-22）：简易讲解版（ai-lab-extend）——①·② 助手公式框 6 个改为“用话说 → 用图看 → 用数字试一次 → 用公式写（可折叠）”的顺序。屏幕上直接显示的公式 ① 36→3 处，② 23→2 处（不含棋盘大小标记，code/formula_count.py）。把 30 秒复习和碗的步骤中的计算式改为文字描述。测验题数和知识索引节点数不变。
- v1.4（2026-11-21）：加入音效（build/sfx.js，无需音频文件，用 Web Audio 生成）——② 硬币叮当、算盘宝思考/慌张、硬币滑动、成功、胜利号角，以及悲壮的游戏结束音；① 放置数字音、违规蜂鸣、完成号角、赛跑结果音。加入音效开/关按钮（记在浏览器中）。
- v1.3 (2026-11-21):② 硬币游戏像素画已加入——封面、一枚硬币留存游戏画面（港口酒馆、算盘宝、对话窗口、玩家哈鲁/西娅/茉雅选择、结果场景）、硬币移动桌面画面（金币、银币滑动移动），以及目录卡片缩略图。
- v1.2 (2026-11-21):① 数独像素画封面及场景两张（做碗、蕾丝）已加入，目录卡片缩略图已更换。
- v1.1 (2026-11-21):② 大航海时代4硬币游戏已加入；目录③迷宫（准备中）已移动；①整理结尾添加了②的链接。公共解说框样式已分离至 build/page.css。
- v1.0 (2026-11-21):系列目录及①数独首次公开。

---

<a id="ja"></a>

# AIで解くゲームシリーズ

研究室の仲間ハル・シア・モアがプレイヤーになってゲームを実際に解き、AIが同じゲームをどう解くかを追いかける研究室解説シリーズです。

- シリーズ目次: https://adminmrobo.github.io/ai_game_lab/index.ja.html
- 執筆: アン・サンソン (株式会社M-Robo 代表) · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 編 | ゲーム | 主題 | ページ |
|---|---|---|---|
| ① | スドク | AIはスドクをどう解くのか？ — エネルギーモデル(器づくり・ボール転がし) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | 大航海時代4 コインゲーム | AIは必勝法をどう見つけるのか？ — 後ろから考える(ゲーム木)・自分で打ちながら学ぶ(Q学習)・すべての手を探す(幅優先探索) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | 大航海時代2 ダイス | AIは確率でどう選ぶのか？ — すべての場合を数える(場合の数)・転がして見当をつける(モンテカルロ) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | 大航海時代2 ブラックジャック | AIはカードを引くか止めるかをどう決めるのか？ — ディーラーを見抜く・期待値表(ベルマン)・やってみて平均を取る(モンテカルロ学習) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | スライムレース(リネージュのスライム競争場をアレンジ) | 強化学習は知らない確率をどう学ぶのか？ — 探索と活用(ε-greedy)・おまけをあげる(UCB)・状態を見て選ぶ(文脈バンディット) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | 迷路 | 準備中 | — |

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合にその言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## フォルダ
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## ビルドと検算
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① スドク — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | スドクはどんなゲームか | 4×4の練習盤、9×9の易しい・普通 |
| 2 | ペナルティを数える | ペナルティの虫眼鏡 |
| 3 | 器の形にする | 空きマス2〜6個の盤のすべての答えを、ペナルティの高さで立てる |
| 4 | なぜ「エネルギー」なのか | ボールを置いてみる |
| 5 | 器づくり(学習) | ペナルティ表を学ぶ |
| 6 | ボール転がし(推論) | 揺らしの調整、AI判断コーナー |
| レース | ハル 0 · シア 0.45 · モア 0.9 | 予測、レース、10回ずつ回してみる |

元の論文: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

検算(種を固定した40回): ハル 40回すべて小さな窪みに閉じ込め · シア 40/40成功(平均959歩) · モア 0/40

## ② 大航海時代4 コインゲーム — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | コインゲーム2種類(コインを1枚残す・コインを動かす) | — |
| 2 | 主判ボットとコインを1枚残す | 開始枚数・先攻の選び方、ハルのヒント |
| 3 | 後ろから考える(ゲーム木) | 1〜25枚の勝敗表、AI判断コーナー(先攻は必ず有利?) |
| 4 | 自分で打ちながら学ぶ(Q学習) | 点数表1〜1000回、主判ボットと100回 |
| 5 | コインを動かす — すべての手を探す(幅優先探索) | 自分で動かす、手ごとの配置、攻略記事の検算 |
| 対決 | ハル10回 · シア100回 · モア1000回で育てたAI 対 主判ボット | 予測、対決 |

検算: 負ける位置 1, 5, 9, 13, 17, 21, 25 · 主判ボット相手の平均勝利(種10個) 10回16 / 100回90 / 300回以上100 · コインを動かす配置10通り、最短2手 · 検索要約の5手の解説は2手目が無駄手、4手目で既に銀銀金金金。

原作ゲームの絵・人物絵は使っていません(ルールのみ説明)。ピクセルアートの指示文: `COVER_PROMPTS_ai_game_coin.md`

## ③ 大航海時代2 ダイス — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | サイコロ5個のポーカー(3人、1回振り直し)、役の表 | — |
| 2 | 酒場のテーブルの3人 | 主判ボット・ショウジョウバエ研究員と対戦、ハルのヒント(正確な勝率) |
| 3 | すべての場合を数える | 7,776通りを数える、AI判断コーナー(役は貴重な順?) |
| 4 | 振り直すサイコロを選ぶ(完全列挙) | 場面ごとに残すたびの勝率 |
| 5 | 転がして見当をつける(モンテカルロ) | 10・100・1,000回ずつ転がし、正解の線と比べる |
| 対決 | 勘 · 30回 · 300回 · すべての場合を数える | 同じ200戦、期待勝率 |

検算(種を固定した1,500戦、期待勝率): 勘 33.4% · 30回 33.2% · 300回 35.4% · すべての場合を数える 35.7%。最初の振りの役の場合の数 6・150・300・240・1,200・1,800・3,600・480(ストレート < フルハウス、ノーペア < ワンペア)。

## ④ 大航海時代2 ブラックジャック — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | 引く・止めるだけのブラックジャック(ディーラーは17で止まる、無限デッキ) | — |
| 2 | ディーラーの主判ボットと1ゲーム | ハルのヒント(二つの期待値) |
| 3 | ディーラーを見抜く | ディーラーのカードごとの最終結果の分布 |
| 4 | 期待値表(ベルマン) | 引く・止める表、AI判断コーナー(16なら必ず止める?) |
| 5 | やってみて平均を取る(モンテカルロ学習、探索スタート) | 1千・1万・10万ゲームの学習、正解の表と比べる |
| 対決 | ディーラーのまね · 絶対にバーストしない · 覚えた表 | 同じカード2万ゲーム、累積チップのグラフ |

検算: ディーラー6のときバーストする確率 42.3% · 1ゲームあたりの平均が最も良い表 −2.42%、ディーラーのまね −5.67%、バーストしない −9.07% · 10万ゲーム学習の表の正解一致 192/200(種5個の平均)。

## ⑤ スライムレース — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | 研究室のスライム競争場(5匹、状態、固定オッズ)、多腕スロットマシンの問題 | — |
| 2 | 自分で応援する | レースの画面、ハルの記録表 |
| 3 | 探索と活用(ε-greedy) | ε 0・0.1・0.3、本当の取り分を開いてみる、AI判断コーナー(人気のスライムだけ?) |
| 4 | おまけをあげる(UCB) | 3つの方法 × 20回 × 1,000回のレース |
| 5 | 状態を見て選ぶ(文脈バンディット) | (スライム × 状態)15通りの平均 |
| 対決 | モンモンだけ · ε-greedy · 状態を見て | 同じ1,000回のレース、クッキーの収支グラフ |

検算(20万回のレース): 返ってくる取り分 モンモン 0.83 · モンゴ 1.06(唯一1を超える) · 1,000回でモンゴを見つけた率 UCB 14/20、ε-greedy 9/20、探索なし 4/20 · クッキーの収支 状態を見る +202、モンモンだけ −157。

原作ゲームの絵・人物(③④ KOEI『大航海時代2』、⑤ NCSOFT『リネージュ』のスライムとNPC)は使っていません(ルールや枠組みのみ説明、お金の代わりに練習チップ・クッキー)。絵はGensparkで作ったピクセルアート(表紙・背景・スプライト・結果の場面、`build/import_art.py`でWebP変換)、絵の指示文: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## 修正内容
- v1.7 (2026-11-27): ③・④・⑤ のピクセルアートを反映 — 表紙・目次サムネイル、ダイスのテーブルとサイコロの絵、ブラックジャックのカードのテーブル・ディーラー主判ボットの表情・カードの裏面、スライム競争場(絵に合わせてレーン・ゴールラインを配置)・スライム5匹(跳ねる絵を含む)、3編の結果の場面(build/game.jsの結果の覆い)。スマホ画面のテーブル配置を整理。窓口の絵は格子模様の問題で保留。
- v1.6 (2026-11-27): ③ 大航海時代2 ダイス · ④ 大航海時代2 ブラックジャック · ⑤ スライムレース(強化学習) を追加、目次カード3枚(迷路は⑥ 準備中)、効果音(サイコロ・カード・スライム・スタート)、共通の build/game.js · game.css · kgcommon.py、検算 code/check_dice・blackjack・slime.js、Gensparkの絵の指示文3種。仮の表紙は絵が来たら自動で切り替わる。
- v1.5 (2026-11-22): やさしい説明版(ai-lab-extend) — ①・② 助手の数式箱6つを「言葉で言うと → 図で見る → 数字で一度 → 式で書くと(折りたたみ)」の順に書き直し。画面にすぐ見える数式表示 ① 36→3か所、② 23→2か所(盤の大きさの表記を除く、code/formula_count.py)。30秒復習・器の段階の計算式を言葉に変えた。クイズ数・知識索引のノード数はそのまま。
- v1.4 (2026-11-21): 効果音を追加(build/sfx.js、音源ファイルなしでWeb Audioにより生成) — ② コインのチャリン・主判ボットの考え中/動揺・コインのすべり・成功・勝利のファンファーレ・無残なゲームオーバー、① 数字を置く音・ルール違反のブザー・完成のファンファーレ・レースの結果。効果音のオン/オフボタン(ブラウザに記憶)。
- v1.3 (2026-11-21): ② コインゲームのピクセルアート反映 — 表紙、1枚残しゲームの画面（港の酒場・アバボット・会話ウィンドウ・プレイヤーのハル／シア／モア選択・結果場面）、コイン移動テーブルの画面（金貨・銀貨がすべって移動）、目次カードのサムネイル。
- v1.2 (2026-11-21): ① 数独のピクセルアート表紙・場面2枚（器づくり、レース）を反映、目次カードのサムネイルを差し替え。
- v1.1 (2026-11-21): ② 大航海時代4のコインゲームを追加、目次 ③ 迷路（準備中）へ移動、① 整理の最後に ② へのリンク。共通の解説ボックスのスタイルを build/page.css に分離。
- v1.0 (2026-11-21): シリーズの目次と ① 数独の初公開。

---

<a id="uz"></a>

# AI bilan oʻynab oʻrganing seriyasi

Laboratoriya a’zolari Haru, Sia va Moa o‘yinchi sifatida o‘yinni o‘zlari yechadi, sun’iy intellekt xuddi shu o‘yinni qanday yechishini kuzatadi — laboratoriya sharhi seriyasi.

- Seriya mundarijasi: https://adminmrobo.github.io/ai_game_lab/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Qism | O‘yin | Mavzu | Sahifa |
|---|---|---|---|
| ① | Sudoku | Sun’iy intellekt sudokuni qanday yechadi? — Energiya modeli (idish yasash · to‘p dumalatish) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | Dengiz asri 4 tanga o‘yini | Sun’iy intellekt g‘alaba yo‘lini qanday topadi? — Orqadan hisoblash (o‘yin daraxti) · o‘zini o‘zi o‘ynab o‘rganish (Q-o‘rganish) · barcha yurishlarni topish (kenglik bo‘yicha qidirish) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | Dengiz asri 2 zar o‘yini | Sun’iy intellekt ehtimollikni qanday tanlaydi? — barcha holatlarni sanash (kombinatorika) · tashlab baholash (Monte-Karlo) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | Dengiz asri 2 blekjek | Sun’iy intellekt olish yoki to‘xtashni qanday hal qiladi? — dilerni hisoblash · qiymatlar jadvali (Bellman) · o‘ynab o‘rtacha olish (Monte-Karlo o‘rganish) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | Shilimshiq poygasi (Lineage shilimshiq poyga maydonidan moslashtirilgan) | Mustahkamlovchi o‘rganish noma’lum ehtimollikni qanday o‘rganadi? — izlash va foydalanish (ε-ochko‘z) · bonus berish (UCB) · holatga qarab tanlash (kontekstli bandit) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | Labirint | Tayyorlanmoqda | — |

## Til

Bu seriya asl koreys nusxasi va 6 ta tilda ko‘rinishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxati yoki pastki o‘ng burchakdagi 🌐 belgidan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreys sahifasiga birinchi marta kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi nusxaga o‘tiladi. Tarjima manzili orqali kirsangiz, o‘sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, shu tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Papka
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## Yig‘ish va tekshirish
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① Sudoku — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Sudoku qanday o‘yin | 4×4 mashq taxtasi, 9×9 oson va o‘rta |
| 2 | Jarimalarni sanash | Jarima ko‘zoynagi |
| 3 | Idish shaklida yasash | 2–6 bo‘sh joyli taxtaning barcha javoblarini jarima balandligida qurish |
| 4 | Nega "energiya" | To‘p qo‘yib ko‘ring |
| 5 | Idish yasash (o‘rganish) | Jarimalar jadvalini o‘rganish |
| 6 | To‘p dumalatish (xulosa) | Silkitishni sozlash, AI qaror burchagi |
| Poyga | Haru 0 · Sia 0,45 · Moa 0,9 | Bashorat, poyga, 10 martadan aylantirib ko‘rish |

Asosiy maqola: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

Tekshiruv (urug‘ qotirilgan 40 o‘yin): Haru 40 tasi kichik chuqurchada qoldi · Sia 40/40 muvaffaqiyat (o‘rtacha 959 qadam) · Moa 0/40

## ② Dengiz asri 4 tanga o‘yini — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Tanga o‘yinining ikki turi (1 tanga qoldirish · tanga ko‘chirish) | — |
| 2 | Ajdarbot va 1 tangani qoldirish | Boshlang‘ich sonini va birinchi yurishni tanlash, Haruning maslahati |
| 3 | Orqadan hisoblash (o‘yin daraxti) | 1–25 tanga g‘alaba/mag‘lubiyat jadvali, AI qaror burchagi (birinchi yurish doim foydalimi?) |
| 4 | O‘zini o‘ynab o‘rganish (Q-o‘rganish) | 1–1000 o‘yin ball jadvali, Ababot bilan 100 o‘yin |
| 5 | Tanga ko‘chirish — barcha yurishlarni topish (kenglik bo‘yicha qidirish) | Qo‘lda ko‘chirish, har yurishning joylashuvi, maqola tekshiruvi |
| Duel | Haru 10 o‘yin · Sia 100 o‘yin · Moa 1000 o‘yin bilan o‘rgatilgan AI va Ababot | Bashorat, duel |

Tekshiruv: yutqazadigan joylar 1, 5, 9, 13, 17, 21, 25 · Ababotga qarshi o‘rtacha g‘alaba (10 urug‘) 10 o‘yin 16 / 100 o‘yin 90 / 300 va undan ko‘p 100 · tanga ko‘chirish 10 xil joylashuv, eng qisqa 2 yurish · qidiruv xulosasidagi besh yurish yechimi 2-yurishda behuda, 4-yurishda oltin-oltin-oltin-kumush-kumush allaqachon.

Asl o‘yin rasmlari va qahramon rasmlari ishlatilmagan (faqat qoidalar tushuntirilgan). Piksel-art ko‘rsatma: `COVER_PROMPTS_ai_game_coin.md`

## ③ Dengiz asri 2 zar o‘yini — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Besh zarli poker (uch kishi, bir marta qayta tashlash), hadlar jadvali | — |
| 2 | Port stolidagi uch kishi | Ababot va chivinlar bilan o‘yin, Haruning maslahati (aniq g‘alaba ehtimoli) |
| 3 | Barcha holatlarni sanash | 7 776 ta holatni sanash, AI hukm burchagi (kombinatsiyalar qadri?) |
| 4 | Qayta tashlanadigan zarlarni tanlash (to‘liq sanash) | Har bir qoldirish holatining g‘alaba ehtimoli |
| 5 | Tashlab baholash (Monte-Karlo) | 10·100·1 000 marta tashlab, toʻgʻri chiziq bilan solishtirish |
| Duel | His · 30 marta · 300 marta · barcha holatlarni sanash | Bir xil 200 o‘yin, kutilgan g‘alaba foizi |

Tekshiruv (urugʻ belgilangan 1 500 oʻyin, kutilgan gʻalaba ulushi): sezgi 33,4% · 30 marta 33,2% · 300 marta 35,4% · hamma holatni sanash 35,7%. Birinchi tashlash kombinatsiyalari soni 6·150·300·240·1 200·1 800·3 600·480 (strit < fulhaus, yuqori juftlik < juftlik).

## ④ Dengiz asri 2 blekjek — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Faqat olish va to‘xtash bilan blekjek (diler 17da to‘xtaydi, cheksiz deck) | — |
| 2 | Diler AbaBot bilan bir oʻyin | Haruning maslahati (ikki kutilgan qiymat) |
| 3 | Dilerni hisoblash | Diler kartasiga qarab yakuniy natijalar taqsimoti |
| 4 | Qiymatlar jadvali (Bellman) | Olish/to‘xtash jadvali, AI qaror burchagi (16 bo‘lsa doim to‘xtashmi?) |
| 5 | O‘ynab o‘rtacha olish (Monte-Karlo o‘rganish, izlashni boshlash) | 1ming · 10ming · 100ming o‘yin o‘rganish, to‘g‘ri jadval bilan solishtirish |
| Duel | Dilerga taqlid · hech qachon ortiqcha ketmaslik · o‘rgangan jadval | Bir xil 20 000 o‘yin, yig‘ilgan chip grafigi |

Tekshiruv: diler 6 bo‘lganda ortiqcha ketish ehtimoli 42,3% · bir o‘yin o‘rtacha eng yaxshi jadval −2,42%, diler taqlidi −5,67%, ortiqcha ketmaslik −9,07% · 100 ming o‘yin o‘rgangan jadval to‘g‘ri javobi 192/200 (5 urug‘ o‘rtachasi).

## ⑤ Shilimshiq poygasi — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Laboratoriya shilimshiq poyga maydoni (5 shilimshiq, holat, belgilangan koeffitsiyent), ko‘p yo‘lli slot masalasi | — |
| 2 | Oʻzingiz qoʻllab-quvvatlang | Poyga ekrani, Haruning yozuv jadvali |
| 3 | Izlash va foydalanish (ε-ochko‘z) | ε 0 · 0,1 · 0,3, haqiqiy ulushni ochish, AI qaror burchagi (faqat mashhur shilimshiqmi?) |
| 4 | Bonus berish (UCB) | Uch usul × 20 marta × 1 000 poyga |
| 5 | Holatga qarab tanlash (kontekstli bandit) | (shilimshiq × holat) 15 xil o‘rtacha |
| Duel | Faqat Yumshoq · ε-ochko‘z · holatga qarab | Bir xil 1 000 poyga, kuki balansi grafigi |

Tekshiruv (200 000 poyga): qaytariladigan ulush Yumshoq 0,83 · Moʻngʻiloy 1,06 (yagona 1 dan katta) · 1 000 poyada Moʻngʻiloyni topish UCB 14/20, ε-ochgʻgʻ 9/20, tajribasiz 4/20 · kuki balansi holatni koʻrish +202, faqat Yumshoq −157.

Asl o‘yin rasmlari va qahramonlari (③④ KOEI «Dengiz asri 2», ⑤ NCsoft «Lineage» shilimshiqlari va NPClari) ishlatilmagan (faqat qoidalar va shakl tushuntirilgan, pul o‘rniga o‘quv chiplari va kukilar). Rasmlar Genspark bilan yaratilgan piksel-art (muqova, fon, sprite, natija sahnalari, `build/import_art.py` bilan WebP), rasm ko‘rsatmalari: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## Tuzatilgan joylar
- v1.7 (2026-11-27): ③·④·⑤ piksel-art joriy etildi — muqova va mundarija miniatyuralari, zar stoli va zar rasmlari, blekjek kartalar stoli, diler Ababot ifodasi va karta orqasi, shilimshiq poyga maydoni (rasmga mos yo‘laklar va finish chizig‘i), besh shilimshiq (sakrash rasmi bilan), uchala o‘yin natija sahnalari (build/game.js dagi natija qopqog‘i). Telefon ekranida stol joylashuvi tartibga keltirildi. Kassa rasmi to‘r naqshli muammo tufayli kechiktirildi.
- v1.6 (2026-11-27): ③ Dengiz asri 2 zar o‘yini · ④ Dengiz asri 2 blekjek · ⑤ Shilimshiq poygasi (kuchaytirilgan o‘rganish) qo‘shildi, mundarijada 3 karta (labirint ⑥ tayyorlanmoqda), ovoz effektlari (zar, karta, shilimshiq, start), umumiy build/game.js · game.css · kgcommon.py, tekshiruv code/check_dice · blackjack · slime.js, Genspark rasm ko‘rsatmalari 3 ta. Vaqtinchalik muqova rasm tayyor bo‘lganda avtomatik almashadi.
- v1.5 (2026-11-22): oson tushuntirish varianti (ai-lab-extend) — ①·② da yordamchi formula qutilari 6 ta qayta yozildi: 'so‘z bilan → rasmda ko‘rish → raqam bilan bir marta → formula bilan yozish (yig‘iladi)' tartibida. Ekranda ko‘rinadigan formulalar ①: 36→3 joy, ②: 23→2 joy (taxta o‘lchami yozuvi bundan mustasno, code/formula_count.py). 30 soniyalik takrorlash va idish bosqichidagi hisoblash formulalari so‘z bilan almashtirildi. Savollar soni va bilim indeksi tugunlari o‘zgarmadi.
- v1.4 (2026-11-21): ovoz effektlari qo‘shildi (build/sfx.js, audio fayl yo‘q, Web Audio bilan yaratilgan) — ② tanga jiringlashi, Ababot fikrlashi/xavotiri, tanga sirpanishi, muvaffaqiyat, g‘alaba fanfari, achchiq mag‘lubiyat; ① raqam qo‘yish, qoida buzilishi signali, to‘liq yechim fanfari, poyga natijasi. Ovozni yoqish/o‘chirish tugmasi (brauzerda eslab qolinadi).
- v1.3 (2026-11-21): ② Qirqqa o'yin piksel-san'ati qo'shildi — muqova, bitta tanga qoldirish o'yini ekrani (portdagi meyxona, AbaBot, muloqot oynasi, o'yinchi tanlash — Haru/Sia/Moa — va natija sahnasi), tangalarni ko'chirish stoli ekrani (oltin va kumush tangalar siljiydi), mundarija kartasi miniatyurasi.
- v1.2 (2026-11-21): ① Sudoku piksel-san'atli muqova va 2 ta sahna (idish yasash, poyga) qo'shildi; mundarija kartasi miniatyurasi almashtirildi.
- v1.1 (2026-11-21): ② Buyuk dengiz sayohati 4 tanga o'yini qo'shildi; mundarija ③ labirintga (tayyorlanmoqda) ko'chirildi; ① oxiriga ② ga havola qo'shildi. Umumiy izoh qutisi uslubi build/page.css ga ajratildi.
- v1.0 (2026-11-21): Seriya mundarijasi va ① Sudoku birinchi marta ochildi.

---

<a id="ru"></a>

# Серия «Игры с ИИ»

В этой серии научная лаборатория: Ха-ру, Сия и Моа играют в игры сами, а затем показываются, как ИИ играет в ту же игру.

- Оглавление серии: https://adminmrobo.github.io/ai_game_lab/index.ru.html
- Автор: Ан Сансун (генеральный директор M-Robo) · [о авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Выпуск | Игра | Тема | Страница |
|---|---|---|---|
| ① | Судоку | Как ИИ решает судоку? — модель энергии (лепка чаши · катание шарика) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | Монетная игра из «Пиратов Великой эпохи 4» | Как ИИ находит выигрышную стратегию? — рассуждение с конца (дерево игры) · обучение через самоигру (Q-обучение) · перебор всех ходов (поиск в ширину) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | Кости из «Пиратов Великой эпохи 2» | Как ИИ выбирает по вероятности? — подсчёт всех случаев · прикидка броском (Монте-Карло) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | Блэкджек из «Пиратов Великой эпохи 2» | Как ИИ решает, брать карту или нет? — анализ дилера · таблица ожидаемых значений (Беллман) · обучение на опыте (Монте-Карло) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | Гонка слаймов (адаптация трассы слаймов из «Lineage») | Как обучение с подкреплением учится неизвестным вероятностям? — исследование и использование (ε-жадность) · бонус за неизвестное (UCB) · выбор по состоянию (контекстный бандит) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | Лабиринт | В разработке | — |

## Язык

Эта серия доступна на корейском оригинале и на шести иностранных языках.

- Как выбрать: в меню наверху выберите язык в 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Адрес переводной версии открывается без перехода.
- Добавьте `?lang=en`, как в примере, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Папка
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## Сборка и проверка
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① Судоку — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Что такое судоку | Тренировочная доска 4×4, 9×9 лёгкая и обычная |
| 2 | Подсчёт штрафов | Лупа штрафов |
| 3 | Лепка чаши | Все ответы для досок с 2–6 пустыми ячейками — как высоты чаши |
| 4 | Почему «энергия» | Пусти шарик |
| 5 | Лепка чаши (обучение) | Учим таблицу штрафов |
| 6 | Катание шарика (вывод) | Настройка встряски, блок «ИИ решает» |
| Гонка | Ха-ру 0 · Сия 0.45 · Моа 0.9 | Прогноз, гонка, 10 раундов |

Основная статья: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

Проверка (фиксированный seed, 40 раундов): Ха-ру 40 из 40 застряли в маленькой яме · Сия 40/40 успех (в среднем 959 шагов) · Моа 0/40

## ② Монетная игра из «Пиратов Великой эпохи 4» — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Две монетные игры (оставить 1 монету · передвинуть монеты) | — |
| 2 | Джуфбот и монетная игра «оставь одну» | Выбор количества монет и первого хода, совет Ха-ру |
| 3 | Рассуждение с конца (дерево игры) | Таблица побед/поражений для 1–25 монет, блок «ИИ решает» (первый ход всегда выгоден?) |
| 4 | Обучение через самоигру (Q-обучение) | Таблица очков за 1–1000 партий, Джуфбот и 100 партий |
| 5 | Передвинуть монеты — перебор всех ходов (поиск в ширину) | Ручной ход, расстановка по ходам, проверка по статье |
| Поединок | ИИ, обученный Ха-ру (10 партий), Сией (100) и Моа (1000), против Джуфбота | Прогноз, поединок |

Проверка: проигрышные позиции 1, 5, 9, 13, 17, 21, 25 · средняя победа против Джуфбота (10 семян) 10 партий 16 / 100 партий 90 / 300 и более 100 · расстановка «передвинуть монеты», 10 вариантов, минимум 2 хода · в пятиходовом решении из поиска второй ход — пустой, и на четвёртом уже «ёёё».

Оригинальные игровые картинки и изображения персонажей не использовались (только описание правил). Промпт для пиксель-арта: `COVER_PROMPTS_ai_game_coin.md`

## ③ Кости из «Пиратов Великой эпохи 2» — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Покер с пятью костями (три игрока, одна переброска), таблица комбинаций | — |
| 2 | Три игрока за столом | Игра с Джуфботом и Ко-Ко, совет Ха-ру (точная вероятность) |
| 3 | Подсчёт всех случаев | Перебор 7 776 исходов, блок ИИ-решения (старшинство комбинаций?) |
| 4 | Выбор, какие кости перебросить (полный перебор) | Вероятность победы при каждом варианте оставить кости |
| 5 | Прикидка броском (Монте-Карло) | Бросаем по 10, 100, 1 000 раз и сравниваем с правильным ответом |
| Поединок | Чутьё · 30 раз · 300 раз · подсчёт всех случаев | 200 одинаковых партий, ожидаемый процент побед |

Проверка (фиксированное зерно, 1 500 партий, ожидаемый шанс): интуиция 33.4% · 30 раз 33.2% · 300 раз 35.4% · перебор всех 35.7%. Число исходов первого броска по комбинациям: 6·150·300·240·1 200·1 800·3 600·480 (стрит < фулл-хаус, старшая карта < одна пара).

## ④ Блэкджек из «Пиратов Великой эпохи 2» — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Блэкджек только с «взять» и «стоп» (дилер берёт до 17, колода бесконечная) | — |
| 2 | Партия с дилером Джуфботом | Совет Ха-ру (два ожидаемых значения) |
| 3 | Анализ дилера | Распределение итогов по карте дилера |
| 4 | Таблица ожидаемых значений (Беллман) | Таблица «взять/стоп», блок «ИИ решает» (при 16 всегда стоп?) |
| 5 | Обучение на опыте (Монте-Карло, начало исследования) | Обучение на 1 тыс., 10 тыс. и 100 тыс. раздачах, сравнение с эталонной таблицей |
| Поединок | Имитация дилера · никогда не перебор · выученная таблица | 20 000 одинаковых раздач, график накопленных фишек |

Проверка: при карте дилера 6 перебор 42.3% · средний лучший итог −2.42% за раздачу, имитация дилера −5.67%, без перебора −9.07% · таблица после 100 тыс. раздач совпадает с эталоном в 192/200 (среднее по 5 семенам).

## ⑤ Гонка слаймов — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Лаборатория слаймов (5 слаймов, состояния, фиксированные выплаты), задача с многоруким бандитом | — |
| 2 | Ставить самому | Экран гонки, журнал Ха-ру |
| 3 | Исследование и использование (ε-жадность) | ε 0 · 0.1 · 0.3, раскрытие настоящих долей, блок «ИИ решает» (только популярный слайм?) |
| 4 | Бонус за неизвестное (UCB) | Три способа × 20 раз × 1 000 гонок |
| 5 | Выбор по состоянию (контекстный бандит) | Среднее по 15 вариантам (слайм × состояние) |
| Поединок | Только «Мянгиги» · ε-жадность · по состоянию | Одни и те же 1 000 гонок, график печенек |

Проверка (200 000 гонок): возвращаемая доля Мялыш 0.83 · Комочек 1.06 (единственный больше 1) · найден Комочек за 1 000 гонок: UCB 14/20, ε-жадный 9/20, без исследования 4/20 · доход в печеньках: выбор по состоянию +202, только Мялыш −157.

Оригинальные игровые картинки и персонажи (③④ KOEI «Пираты Великой эпохи 2», ⑤ NCsoft «Lineage» — слаймы и NPC) не использовались (только правила и структура, деньги заменены тренировочными фишками и кукисами). Картинки — пиксель-арт, созданный в Genspark (обложки, фон, спрайты, сцены результатов; конверсия в WebP — `build/import_art.py`). Промпты: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## Исправления
- v1.7 (2026-11-27): пиксель-арт для ③ ④ ⑤ — обложки и миниатюры оглавления, стол и кости в «Костях», карточные столы, рубашки карт и мимика дилера-Джуфбота в блэкджеке, трасса слаймов (дорожки и финиш по картинке), пять слаймов (включая прыжковые кадры), сцены результатов трёх игр (обложки результатов в build/game.js). Исправлена раскладка столов на мобильном. Картинка кассы отложена из-за сетки.
- v1.6 (2026-11-27): добавлены ③ Кости «Пиратов Великой эпохи 2», ④ Блэкджек «Пиратов Великой эпохи 2», ⑤ Гонка слаймов (обучение с подкреплением); в оглавлении три карточки (лабиринт — ⑥ в разработке), звуки (кости, карты, слаймы, старт), общие build/game.js·game.css·kgcommon.py, проверки code/check_dice·blackjack·slime.js, три промпта для Genspark. Временная обложка заменится автоматически, когда появятся картинки.
- v1.5 (2026-11-22): облегчённая версия (ai-lab-extend) — шесть блоков формул ассистента в ① и ② переписаны в порядке «словами → картинкой → на числах → формулой (свёрнуто)». Формулы, видимые сразу на экране: ① 36→3, ② 23→2 (без обозначений размера доски, code/formula_count.py). Расчёты в 30-секундном повторении и на этапах чаши переписаны словами. Число тестов и узлов Указателя знаний не изменилось.
- v1.4 (2026-11-21): добавлены звуки (build/sfx.js, без звуковых файлов, через Web Audio) — ② звон монет, ИИ думает/растерян, скольжение монет, успех, фанфары победы, трагичный конец; ① звук установки числа, сигнал нарушения, фанфары при заполнении, результат гонки. Кнопка включения/выключения звука (запоминается в браузере).
- v1.3 (2026-11-21): ② Пиксельная графика игры с монетами — обложка, экран игры «Оставить 1 монету» (портовая таверна, АбаБот, окно диалога, выбор игроков Хару/Сия/Моа, сцена результата), экран стола «Перенос монет» (золотые и серебряные монеты скользят при перемещении), миниатюры карточек оглавления.
- v1.2 (2026-11-21): ① Пиксельная обложка судоку и две сцены (создание миски, гонки) обновлены, миниатюра карточки оглавления заменена.
- v1.1 (2026-11-21): ② Добавлена игра с монетами «Эпоха великих открытий 4», в оглавлении ③ Лабиринт (в разработке) перенесён, ① в конце раздела добавлена ссылка на ②. Стиль общих блоков пояснений вынесен в build/page.css.
- v1.0 (2026-11-21): Оглавление серии и первая публикация ① Судоку.

---

<a id="vi"></a>

# Loạt game với AI

Đây là loạt giải thích trong phòng thí nghiệm, nơi Haru, Sia và Moa, các thành viên trong phòng, trực tiếp chơi và theo dõi cách AI giải cùng game.

- Mục lục loạt: https://adminmrobo.github.io/ai_game_lab/index.vi.html
- Bài viết: Ahn Sangsun (Giám đốc (Công ty) M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Phần | Trò chơi | Chủ đề | Trang |
|---|---|---|---|
| ① | Sudoku | AI giải sudoku như thế nào? — Mô hình năng lượng (nặn bát · lăn bóng) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | Game đồng xu Đại hàng hải 4 | AI tìm nước thắng như thế nào? — Tính ngược từ cuối (cây trò chơi) · Tự chơi để học (học Q) · Tìm mọi nước (tìm theo chiều rộng) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | Xúc xắc Đại hàng hải 2 | AI chọn theo xác suất như thế nào? — Đếm mọi trường hợp (số trường hợp) · Gieo thử để ước lượng (Monte Carlo) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | Blackjack Đại hàng hải 2 | AI quyết định rút hay dừng như thế nào? — Suy từ phía nhà cái · Bảng kỳ vọng (Bellman) · Chơi rồi lấy trung bình (Monte Carlo học) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | Đua slime (phỏng theo trường đua slime Lineage) | Học tăng cường học xác suất chưa biết như thế nào? — Thăm dò và khai thác (ε-tham lam) · Thưởng thêm (UCB) · Xem trạng thái rồi chọn (bandit ngữ cảnh) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | Mê cung | Đang chuẩn bị | — |

## Ngôn ngữ

Loạt này có bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn từ hộp 🌐 Ngôn ngữ ở menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Khi vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` (ví dụ) vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Thư mục
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## Build và kiểm tra
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① Sudoku — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Sudoku là game thế nào | Bảng luyện 4×4, 9×9 dễ · vừa |
| 2 | Đếm phạt | Kính lúp phạt |
| 3 | Dựng hình bát | Vẽ chồng độ cao phạt của mọi đáp án các bảng có 2 đến 6 ô trống |
| 4 | Vì sao gọi là "năng lượng" | Thả bóng thử |
| 5 | Nặn bát (học) | Học bảng phạt |
| 6 | Lăn bóng (suy luận) | Điều chỉnh lắc, mục AI phán đoán |
| Cuộc đua | Haru 0 · Sia 0,45 · Moa 0,9 | Dự đoán, đua, quay 10 ván |

Bài báo gốc: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

Kiểm tra (hạt giống cố định 40 ván): Haru 40/40 ván đều kẹt trong hố nhỏ · Sia 40/40 thành công (trung bình 959 bước) · Moa 0/40

## ② Game đồng xu Đại hàng hải 4 — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Hai game đồng xu (giữ 1 đồng xu · chuyển đồng xu) | — |
| 2 | AbaBot và trò để lại 1 đồng | Chọn số lượng ban đầu và người đi trước, lời gợi ý của Haru |
| 3 | Tính ngược từ cuối (cây trò chơi) | Bảng thắng thua 1~25 đồng, mục AI phán đoán (người đi trước luôn có lợi?) |
| 4 | Tự chơi để học (Q-learning) | Bảng điểm 1~1000 ván, AbaBot và 100 ván |
| 5 | Chuyển đồng xu — tìm mọi nước (tìm theo chiều rộng) | Tự chuyển, bố trí theo nước, kiểm tra bài hướng dẫn |
| Đối đầu | AI được luyện 10 ván của Haru · 100 ván của Sia · 1000 ván của Moa đấu với AbaBot | Dự đoán, đối đầu |

Kiểm tính: ô thua 1, 5, 9, 13, 17, 21, 25 · thắng trung bình trước AbaBot (10 hạt giống) 10 ván 16 / 100 ván 90 / từ 300 ván trở lên 100 · 10 cách xếp trò dời đồng xu, ngắn nhất 2 nước · lời giải năm nước trong phần tóm tắt tìm kiếm: nước thứ 2 là nước thừa, đến nước thứ 4 đã ra bạc bạc vàng vàng vàng.

Không dùng tranh và nhân vật của game gốc (chỉ mô tả luật). Hướng dẫn pixel art: `COVER_PROMPTS_ai_game_coin.md`

## ③ Xúc xắc Đại hàng hải 2 — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Poker năm xúc xắc của ba người (được gieo lại một lần), bảng bộ | — |
| 2 | Ba người ngồi quanh bàn quán rượu | Đấu với AbaBot và ếch ruồi, lời gợi ý của Haru (xác suất thắng chính xác) |
| 3 | Đếm mọi trường hợp | Đếm 7.776 trường hợp, mục AI phán đoán (bộ bài có thứ tự quý như thế nào?) |
| 4 | Chọn xúc xắc để gieo lại (liệt kê đầy đủ) | Xác suất thắng khi giữ theo từng tình huống |
| 5 | Gieo thử để ước lượng (Monte Carlo) | Gieo 10, 100, 1.000 lần rồi so với đường đáp đúng |
| Đối đầu | Cảm · 30 lần · 300 lần · đếm mọi trường hợp | 200 ván giống nhau, tỉ lệ thắng kỳ vọng |

Kiểm tra (hạt giống cố định 1.500 ván, tỷ lệ thắng kỳ vọng): đoán 33,4% · 30 lần 33,2% · 300 lần 35,4% · đếm mọi trường hợp 35,7%. Số trường hợp của hạng bài tung đầu: 6·150·300·240·1.200·1.800·3.600·480 (sảnh < cù lũ, không đôi < một đôi).

## ④ Blackjack Đại hàng hải 2 — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Blackjack chỉ có rút và dừng (nhà cái dừng ở 17, bộ bài vô hạn) | — |
| 2 | Một ván với AbaBot làm nhà cái | Lời gợi ý của Haru (hai kỳ vọng) |
| 3 | Suy từ nhà cái | Phân bố kết quả cuối theo lá bài nhà cái |
| 4 | Bảng kỳ vọng (Bellman) | Bảng rút/dừng, mục AI phán đoán (16 thì luôn dừng?) |
| 5 | Chơi rồi lấy trung bình (Monte Carlo học, bắt đầu thăm dò) | Học 1 nghìn, 10 nghìn, 100 nghìn ván, so với bảng đáp đúng |
| Đối đầu | Bắt chước nhà cái · không bao giờ quá · bảng đã học | Cùng 20 nghìn ván bài, biểu đồ chip tích lũy |

Kiểm tra: khi nhà cái là 6 thì xác suất quá là 42,3% · trung bình mỗi ván bảng tốt nhất −2,42%, bắt chước nhà cái −5,67%, không quá −9,07% · học 100 nghìn ván, trùng đáp đúng 192/200 (trung bình 5 hạt giống).

## ⑤ Đua slime — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Đường đua slime của phòng (5 con, trạng thái, tỉ lệ cố định), bài toán máy đánh bạc nhiều khe | — |
| 2 | Cổ vũ trực tiếp | Màn đua, bảng ghi chép của Haru |
| 3 | Thăm dò và khai thác (ε-tham lam) | ε 0 · 0,1 · 0,3, mở phần thưởng thật, mục AI phán đoán (chỉ con đang nổi?) |
| 4 | Thưởng thêm (UCB) | Ba cách × 20 lần × 1.000 cuộc đua |
| 5 | Xem trạng thái rồi chọn (bandit ngữ cảnh) | Trung bình 15 trường hợp (slime × trạng thái) |
| Đối đầu | Chỉ Mallang · ε-tham lam · xem trạng thái | Cùng 1.000 cuộc đua, biểu đồ thu chi bánh quy |

Kiểm chứng (200 nghìn lượt đua): phần thưởng trung bình Malang 0,83 · Mongri 1,06 (duy nhất vượt 1) · với 1.000 lượt tìm được Mongri UCB 14/20, ε-tham lam 9/20, không khám phá 4/20 · cân bằng cookie xem trạng thái +202, chỉ Malang −157.

Không dùng tranh và nhân vật của game gốc (③④ KOEI 「Đại hàng hải 2」, ⑤ NC Soft 「Lineage」 slime và NPC): chỉ mô tả luật và khung (thay tiền bằng chip thực hành, bánh quy). Tranh là pixel art làm bằng Genspark (bìa, nền, sprite, cảnh kết quả, chuyển WebP bằng `build/import_art.py`), hướng dẫn tranh: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## Nội dung đã sửa
- v1.7 (2026-11-27): phản ánh pixel art ③·④·⑤ — thumbnail bìa và mục lục, bàn xúc xắc và hình xúc xắc, bàn bài blackjack, biểu cảm trợ lý AbaBot và mặt sau lá bài, đường đua slime (bố trí làn và vạch đích theo tranh), năm con slime (kèm hình nhảy), cảnh kết quả ba game (lớp phủ kết quả trong build/game.js). Chỉnh bố trí bàn trên màn hình điện thoại. Tranh quầy vé được giữ lại do vấn đề họa tiết lưới.
- v1.6 (2026-11-27): thêm ③ Xúc xắc Đại hàng hải 2 · ④ Blackjack Đại hàng hải 2 · ⑤ Đua slime (học tăng cường), mục lục 3 thẻ (mê cung là ⑥ đang chuẩn bị), hiệu ứng âm thanh (xúc xắc, lá bài, slime, xuất phát), build/game.js · game.css · kgcommon.py dùng chung, kiểm tra code/check_dice · blackjack · slime.js, 3 hướng dẫn tranh Genspark. Bìa tạm tự chuyển khi có tranh.
- v1.5 (2026-11-22): bản giải thích dễ (ai-lab-extend) — viết lại 6 hộp công thức của trợ lý trong ① và ② theo thứ tự 'nói bằng lời → xem bằng hình → thử bằng số → viết công thức (gấp)'. Số công thức hiện trực tiếp: ① 36→3 chỗ, ② 23→2 chỗ (không tính ghi kích thước bảng, code/formula_count.py). Đổi công thức tính trong bước 30 giây ôn tập và nặn bát thành lời. Số câu đố và số nút chỉ mục kiến thức không đổi.
- v1.4 (2026-11-21): thêm hiệu ứng âm thanh (build/sfx.js, tạo bằng Web Audio không cần file âm thanh) — ② tiếng đồng xu leng keng, tiếng suy nghĩ/hoảng của AbaBot, tiếng đồng xu trượt, tiếng thành công, kèn chiến thắng, tiếng thua thảm; ① tiếng đặt số, còi báo vi phạm luật, kèn hoàn thành, kết quả đua. Thêm nút bật/tắt âm thanh (được trình duyệt ghi nhớ).
- v1.3 (2026-11-21): ② Đã thêm pixel art trò chơi đồng xu — bìa, màn hình trò chơi Giữ lại 1 đồng xu (quán rượu bến cảng, AbaBot, khung hội thoại, chọn nhân vật Haru/Sia/Moa, cảnh kết quả), màn hình bàn Di chuyển đồng xu (đồng vàng và bạc trượt sang vị trí mới), ảnh thu nhỏ thẻ mục lục.
- v1.2 (2026-11-21): ① Đã cập nhật bìa pixel art Sudoku và hai cảnh (tạo bát, đua), thay ảnh thu nhỏ thẻ mục lục.
- v1.1 (2026-11-21): ② Đã thêm trò chơi đồng xu Đại hàng hải 4; mục lục ③ chuyển sang Mê cung (đang chuẩn bị); liên kết ② ở cuối phần ①. Đã tách kiểu khung giải thích chung sang build/page.css.
- v1.0 (2026-11-21): Mục lục loạt bài và công bố đầu tiên ① Sudoku.

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# AI Game Series

A lab commentary series where lab family members Haru, Sia, and Moa play the games themselves, and then follow how the AI plays the same games.

- Series table of contents: https://adminmrobo.github.io/ai_game_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Episode | Game | Topic | Page |
|---|---|---|---|
| ① | Sudoku | How does AI solve Sudoku? — energy models (building a bowl, rolling a ball) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | Age of Sail 4 coin game | How does AI find a winning strategy? — working backward (game tree), learning by self-play (Q-learning), finding all moves (breadth-first search) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | Age of Sail 2 Dice | How does AI choose with probability? — counting all cases (combinatorics), estimating by rolling (Monte Carlo) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | Age of Sail 2 Blackjack | How does AI decide whether to hit or stand? — working out the dealer, a value table (Bellman), trying and averaging (Monte Carlo learning) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | Slime Race (adapted from the Lineage slime racetrack) | How does reinforcement learning learn unknown probabilities? — exploring vs. using (ε-greedy), giving bonuses (UCB), choosing while seeing the state (contextual bandits) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | Maze | Coming soon | — |

## Language

This series is available in the Korean original and six translated versions.

- How to choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your chosen language is remembered by the browser.
- Automatic switching: on a first visit to the Korean page, if the browser language is supported it moves to that language version. Opening a translated address keeps it as is.
- Add `?lang=en` (for example) to the end of the address to open that language directly.
- Language files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Folder
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## Build and check
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① Sudoku — overview
| Step | Content | Try it yourself |
|---|---|---|
| 1 | What kind of game is Sudoku? | 4×4 practice board, 9×9 easy and normal |
| 2 | Counting penalties | Penalty magnifier |
| 3 | Building the bowl shape | Standing all answers of the 2–6 empty-cell board on the penalty height |
| 4 | Why "energy"? | Drop the ball |
| 5 | Building the bowl (learning) | Learning the penalty table |
| 6 | Rolling the ball (inference) | Shaking control, AI judgment corner |
| Race | Haru 0 · Sia 0.45 · Moa 0.9 | Predict, race, run 10 rounds each |

Source paper: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

Check run (40 rounds with fixed seed): Haru 40/40 stuck in a small dip · Sia 40/40 success (average 959 steps) · Moa 0/40

## ② Age of Sail 4 coin game — overview
| Step | Content | Try it yourself |
|---|---|---|
| 1 | Two coin games (leaving one coin, moving coins) | — |
| 2 | AbaBot and the 1-coin-left game | Choosing starting count and who goes first, Haru's tip |
| 3 | Working backward (game tree) | Win/lose table for 1–25 coins, AI judgment corner (does going first always win?) |
| 4 | Learning by playing itself (Q-learning) | Score table for 1–1000 rounds, 100 rounds vs. AbaBot |
| 5 | Moving coins — finding all moves (breadth-first search) | Moving directly, placement by move, strategy guide check |
| Showdown | AIs trained by Haru 10 rounds · Sia 100 rounds · Moa 1000 rounds vs. AbaBot | Predict, showdown |

Check: losing positions 1, 5, 9, 13, 17, 21, 25 · average wins vs. AbaBot (10 seeds) 10 rounds 16 / 100 rounds 90 / 300+ rounds 100 · 10 placements of moving coins, shortest 2 moves · the five-move solution in the search summary wastes a move at move 2 and is already gold-silver-gold-gold-gold by move 4.

The original game's art and character images were not used (only the rules are explained). Pixel-art prompt: `COVER_PROMPTS_ai_game_coin.md`

## ③ Daewohaehae 2 Dice — structure
| Step | Content | Try it yourself |
|---|---|---|
| 1 | Five-dice poker (three players, one re-roll), hand-ranking table | — |
| 2 | The three people at the table | Play against AbaBot and the Fruit Fly; Haru's tip (exact win probability) |
| 3 | Count all outcomes | Counting 7,776 outcomes, the AI judgment corner (is the hand ranking in order of rarity?) |
| 4 | Choosing which dice to re-roll (full enumeration) | Win probability for each keep choice in each situation |
| 5 | Estimate by rolling (Monte Carlo) | Rolling 10, 100, and 1,000 times each and comparing with the exact line |
| Showdown | Guess · 30 times · 300 times · count all outcomes | The same 200 games, expected win rate |

Check (fixed seed, 1,500 games, expected win rate): gut feeling 33.4% · 30 times 33.2% · 300 times 35.4% · counting every case 35.7%. First-roll hand category counts: 6·150·300·240·1,200·1,800·3,600·480 (straight < full house, no pair < one pair).

## ④ Daewohaehae 2 Blackjack — structure
| Step | Content | Try it yourself |
|---|---|---|
| 1 | Blackjack with only hit and stand (dealer stands on 17, infinite deck) | — |
| 2 | One hand against the dealer AbaBot | Haru's tip (two expected values) |
| 3 | Checking the dealer | Final-result distribution by dealer card |
| 4 | Expected-value table (Bellman) | Hit/stand table, AI verdict corner (always stand on 16?) |
| 5 | Play, then average (Monte Carlo learning, exploration starts) | Learn from 1,000, 10,000, and 100,000 games; compare with the answer table |
| Showdown | Imitating the dealer · never busting · the learned table | 20,000 hands of the same cards, cumulative-chip graph |

Check: busting chance when dealer shows 6 is 42.3% · best table average per hand −2.42%, dealer imitation −5.67%, never bust −9.07% · table learned from 100,000 games matches the answer in 192/200 (average over 5 seeds).

## ⑤ Slime Race — structure
| Step | Content | Try it yourself |
|---|---|---|
| 1 | Lab slime racetrack (5 slimes, status, fixed payouts), multi-armed bandit problem | — |
| 2 | Cheer yourself | Race screen, Haru's record sheet |
| 3 | Exploration and exploitation (ε-greedy) | ε 0 · 0.1 · 0.3, reveal true shares, AI verdict corner (only the popular slime?) |
| 4 | Bonus for uncertainty (UCB) | Three methods × 20 times × 1,000 runs |
| 5 | Choose by looking at the status (contextual bandit) | Average over 15 cases (slime × status) |
| Showdown | Only Malang · ε-greedy · status-aware | Cookie balance graph over the same 1,000 runs |

Check (200,000 runs): returned share Mallang 0.83 · Mongle 1.06 (the only one above 1) · found Mongle in 1,000 runs UCB 14/20, ε-greedy 9/20, no exploring 4/20 · cookie balance state-watching +202, Mallang only −157.

The original game's art and characters (③④ KOEI's 'Daewohaehae 2', ⑤ NCSOFT's 'Lineage' slimes and NPCs) were not used (only the rules and framework are explained, with practice chips and cookies instead of money). The art is pixel art made with Genspark (cover, backgrounds, sprites, result scenes, converted to WebP with `build/import_art.py`). Art prompts: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## Revision notes
- v1.7 (2026-11-27): ③④⑤ pixel art added — cover and contents thumbnails, dice table and dice art, blackjack card table, dealer AbaBot expressions, card backs, slime racetrack (lanes and finish line laid out to match the art), five slimes (including jumping frames), result scenes for the three games (result covers in build/game.js). Tidied the table layout for phone screens. The ticket-booth art is on hold due to a grid-pattern problem.
- v1.6 (2026-11-27): added ③ Daewohaehae 2 Dice · ④ Daewohaehae 2 Blackjack · ⑤ Slime Race (reinforcement learning), contents cards for 3 games (the maze is ⑥, in preparation), sound effects (dice, cards, slime, start), shared build/game.js · game.css · kgcommon.py, checks code/check_dice · blackjack · slime.js, three Genspark art prompts. Placeholder covers switch automatically when the art arrives.
- v1.5 (2026-11-22): plain-language edition (ai-lab-extend) — the six assistant formula boxes in ① and ② are rewritten in the order 'say it in words → see it as a picture → try the numbers → write the formula (collapsed)'. Formulas shown directly on screen: ① 36 → 3 places, ② 23 → 2 places (excluding the board-size notes, code/formula_count.py). The calculations in the 30-second review and bowl steps were turned into words. Quiz count and knowledge-index node count unchanged.
- v1.4 (2026-11-21): sound effects added (build/sfx.js, generated with Web Audio, no audio files) — ② coin clink, AbaBot thinking/panic, coin slide, success, victory fanfare, dramatic game over; ① number placement, rule-violation buzzer, completion fanfare, race results. Sound on/off button (remembered in the browser).
- v1.3 (2026-11-21): ② Added pixel art to the coin game — cover, the one-coin-left game screen (harbor tavern, AbaBot, dialogue box, choosing Haru/Sia/Moa as player, result scene), the coin-moving table screen (gold and silver coins sliding), and the index card thumbnail.
- v1.2 (2026-11-21): ① Added pixel-art Sudoku cover and two scenes (making a bowl, the race) and replaced the index card thumbnail.
- v1.1 (2026-11-21): ② Added the Age of Sail 4 coin game; moved ③ Maze (in preparation) in the index; added a ② link at the end of ①. Moved the shared commentary box style into build/page.css.
- v1.0 (2026-11-21): Series index and the first release of ① Sudoku.

---

<a id="en"></a>

# AI Game Series

A lab commentary series where lab family members Haru, Sia, and Moa play the games themselves, and then follow how the AI plays the same games.

- Series table of contents: https://adminmrobo.github.io/ai_game_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Episode | Game | Topic | Page |
|---|---|---|---|
| ① | Sudoku | How does AI solve Sudoku? — energy models (building a bowl, rolling a ball) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | Age of Sail 4 coin game | How does AI find a winning strategy? — working backward (game tree), learning by self-play (Q-learning), finding all moves (breadth-first search) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | Age of Sail 2 Dice | How does AI choose with probability? — counting all cases (combinatorics), estimating by rolling (Monte Carlo) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | Age of Sail 2 Blackjack | How does AI decide whether to hit or stand? — working out the dealer, a value table (Bellman), trying and averaging (Monte Carlo learning) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | Slime Race (adapted from the Lineage slime racetrack) | How does reinforcement learning learn unknown probabilities? — exploring vs. using (ε-greedy), giving bonuses (UCB), choosing while seeing the state (contextual bandits) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | Maze | Coming soon | — |

## Language

This series is available in the Korean original and six translated versions.

- How to choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your chosen language is remembered by the browser.
- Automatic switching: on a first visit to the Korean page, if the browser language is supported it moves to that language version. Opening a translated address keeps it as is.
- Add `?lang=en` (for example) to the end of the address to open that language directly.
- Language files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Folder
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## Build and check
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① Sudoku — overview
| Step | Content | Try it yourself |
|---|---|---|
| 1 | What kind of game is Sudoku? | 4×4 practice board, 9×9 easy and normal |
| 2 | Counting penalties | Penalty magnifier |
| 3 | Building the bowl shape | Standing all answers of the 2–6 empty-cell board on the penalty height |
| 4 | Why "energy"? | Drop the ball |
| 5 | Building the bowl (learning) | Learning the penalty table |
| 6 | Rolling the ball (inference) | Shaking control, AI judgment corner |
| Race | Haru 0 · Sia 0.45 · Moa 0.9 | Predict, race, run 10 rounds each |

Source paper: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

Check run (40 rounds with fixed seed): Haru 40/40 stuck in a small dip · Sia 40/40 success (average 959 steps) · Moa 0/40

## ② Age of Sail 4 coin game — overview
| Step | Content | Try it yourself |
|---|---|---|
| 1 | Two coin games (leaving one coin, moving coins) | — |
| 2 | AbaBot and the 1-coin-left game | Choosing starting count and who goes first, Haru's tip |
| 3 | Working backward (game tree) | Win/lose table for 1–25 coins, AI judgment corner (does going first always win?) |
| 4 | Learning by playing itself (Q-learning) | Score table for 1–1000 rounds, 100 rounds vs. AbaBot |
| 5 | Moving coins — finding all moves (breadth-first search) | Moving directly, placement by move, strategy guide check |
| Showdown | AIs trained by Haru 10 rounds · Sia 100 rounds · Moa 1000 rounds vs. AbaBot | Predict, showdown |

Check: losing positions 1, 5, 9, 13, 17, 21, 25 · average wins vs. AbaBot (10 seeds) 10 rounds 16 / 100 rounds 90 / 300+ rounds 100 · 10 placements of moving coins, shortest 2 moves · the five-move solution in the search summary wastes a move at move 2 and is already gold-silver-gold-gold-gold by move 4.

The original game's art and character images were not used (only the rules are explained). Pixel-art prompt: `COVER_PROMPTS_ai_game_coin.md`

## ③ Daewohaehae 2 Dice — structure
| Step | Content | Try it yourself |
|---|---|---|
| 1 | Five-dice poker (three players, one re-roll), hand-ranking table | — |
| 2 | The three people at the table | Play against AbaBot and the Fruit Fly; Haru's tip (exact win probability) |
| 3 | Count all outcomes | Counting 7,776 outcomes, the AI judgment corner (is the hand ranking in order of rarity?) |
| 4 | Choosing which dice to re-roll (full enumeration) | Win probability for each keep choice in each situation |
| 5 | Estimate by rolling (Monte Carlo) | Rolling 10, 100, and 1,000 times each and comparing with the exact line |
| Showdown | Guess · 30 times · 300 times · count all outcomes | The same 200 games, expected win rate |

Check (fixed seed, 1,500 games, expected win rate): gut feeling 33.4% · 30 times 33.2% · 300 times 35.4% · counting every case 35.7%. First-roll hand category counts: 6·150·300·240·1,200·1,800·3,600·480 (straight < full house, no pair < one pair).

## ④ Daewohaehae 2 Blackjack — structure
| Step | Content | Try it yourself |
|---|---|---|
| 1 | Blackjack with only hit and stand (dealer stands on 17, infinite deck) | — |
| 2 | One hand against the dealer AbaBot | Haru's tip (two expected values) |
| 3 | Checking the dealer | Final-result distribution by dealer card |
| 4 | Expected-value table (Bellman) | Hit/stand table, AI verdict corner (always stand on 16?) |
| 5 | Play, then average (Monte Carlo learning, exploration starts) | Learn from 1,000, 10,000, and 100,000 games; compare with the answer table |
| Showdown | Imitating the dealer · never busting · the learned table | 20,000 hands of the same cards, cumulative-chip graph |

Check: busting chance when dealer shows 6 is 42.3% · best table average per hand −2.42%, dealer imitation −5.67%, never bust −9.07% · table learned from 100,000 games matches the answer in 192/200 (average over 5 seeds).

## ⑤ Slime Race — structure
| Step | Content | Try it yourself |
|---|---|---|
| 1 | Lab slime racetrack (5 slimes, status, fixed payouts), multi-armed bandit problem | — |
| 2 | Cheer yourself | Race screen, Haru's record sheet |
| 3 | Exploration and exploitation (ε-greedy) | ε 0 · 0.1 · 0.3, reveal true shares, AI verdict corner (only the popular slime?) |
| 4 | Bonus for uncertainty (UCB) | Three methods × 20 times × 1,000 runs |
| 5 | Choose by looking at the status (contextual bandit) | Average over 15 cases (slime × status) |
| Showdown | Only Malang · ε-greedy · status-aware | Cookie balance graph over the same 1,000 runs |

Check (200,000 runs): returned share Mallang 0.83 · Mongle 1.06 (the only one above 1) · found Mongle in 1,000 runs UCB 14/20, ε-greedy 9/20, no exploring 4/20 · cookie balance state-watching +202, Mallang only −157.

The original game's art and characters (③④ KOEI's 'Daewohaehae 2', ⑤ NCSOFT's 'Lineage' slimes and NPCs) were not used (only the rules and framework are explained, with practice chips and cookies instead of money). The art is pixel art made with Genspark (cover, backgrounds, sprites, result scenes, converted to WebP with `build/import_art.py`). Art prompts: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## Revision notes
- v1.7 (2026-11-27): ③④⑤ pixel art added — cover and contents thumbnails, dice table and dice art, blackjack card table, dealer AbaBot expressions, card backs, slime racetrack (lanes and finish line laid out to match the art), five slimes (including jumping frames), result scenes for the three games (result covers in build/game.js). Tidied the table layout for phone screens. The ticket-booth art is on hold due to a grid-pattern problem.
- v1.6 (2026-11-27): added ③ Daewohaehae 2 Dice · ④ Daewohaehae 2 Blackjack · ⑤ Slime Race (reinforcement learning), contents cards for 3 games (the maze is ⑥, in preparation), sound effects (dice, cards, slime, start), shared build/game.js · game.css · kgcommon.py, checks code/check_dice · blackjack · slime.js, three Genspark art prompts. Placeholder covers switch automatically when the art arrives.
- v1.5 (2026-11-22): plain-language edition (ai-lab-extend) — the six assistant formula boxes in ① and ② are rewritten in the order 'say it in words → see it as a picture → try the numbers → write the formula (collapsed)'. Formulas shown directly on screen: ① 36 → 3 places, ② 23 → 2 places (excluding the board-size notes, code/formula_count.py). The calculations in the 30-second review and bowl steps were turned into words. Quiz count and knowledge-index node count unchanged.
- v1.4 (2026-11-21): sound effects added (build/sfx.js, generated with Web Audio, no audio files) — ② coin clink, AbaBot thinking/panic, coin slide, success, victory fanfare, dramatic game over; ① number placement, rule-violation buzzer, completion fanfare, race results. Sound on/off button (remembered in the browser).
- v1.3 (2026-11-21): ② Added pixel art to the coin game — cover, the one-coin-left game screen (harbor tavern, AbaBot, dialogue box, choosing Haru/Sia/Moa as player, result scene), the coin-moving table screen (gold and silver coins sliding), and the index card thumbnail.
- v1.2 (2026-11-21): ① Added pixel-art Sudoku cover and two scenes (making a bowl, the race) and replaced the index card thumbnail.
- v1.1 (2026-11-21): ② Added the Age of Sail 4 coin game; moved ③ Maze (in preparation) in the index; added a ② link at the end of ①. Moved the shared commentary box style into build/page.css.
- v1.0 (2026-11-21): Series index and the first release of ① Sudoku.

---

<a id="zh"></a>

# 用 AI 玩游戏系列

这是一个实验室讲解系列：实验室成员 Haru、Sia、Moa 作为玩家亲自试玩游戏，并跟着看 AI 如何玩同一个游戏。

- 系列目录：https://adminmrobo.github.io/ai_game_lab/index.zh.html
- 作者：安尚善（(株)M-Robo CEO） · [作者介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 篇 | 游戏 | 主题 | 页面 |
|---|---|---|---|
| ① | 数独 | AI 是怎样解数独的？— 能量模型（造碗、滚球） | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | 大航海时代 4 硬币游戏 | AI 怎样找到必胜法？— 从后往前推（博弈树）、自己下棋学习（Q 学习）、找出所有走法（广度优先搜索） | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | 大航海时代 2 骰子 | AI 怎样用概率做选择？— 数完所有情况（组合数）、掷着估计（蒙特卡洛） | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | 大航海时代 2 二十一点 | AI 怎样决定要不要拿牌？— 看庄家、期望值表（贝尔曼）、玩过后取平均（蒙特卡洛学习） | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | 史莱姆赛跑（改编自天堂史莱姆赛场） | 强化学习怎样学习未知的概率？— 探索与利用（ε-贪心）、给奖励（UCB）、看状态再选（上下文赌博机） | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | 迷宫 | 筹备中 | — |

## 语言

本系列有韩文原版和 6 种外文版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是支持的语言，会切换到对应语言版。若通过译文网址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 文件夹
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## 构建与校验
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① 数独 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 数独是怎样的游戏 | 4×4 练习板，9×9 简单·普通 |
| 2 | 数罚分 | 罚分放大镜 |
| 3 | 做成碗的形状 | 把 2～6 个空格的所有答案按罚分高度排成碗 |
| 4 | 为什么叫“能量” | 放球试试 |
| 5 | 造碗（学习） | 学习罚分表 |
| 6 | 滚球（推理） | 调节摇晃，AI 判断角 |
| 赛跑 | Haru 0 · Sia 0.45 · Moa 0.9 | 预测、赛跑、各跑 10 局看看 |

基础论文：Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

校验（固定种子 40 局）：Haru 40 局全部困在小洼地 · Sia 40/40 成功（平均 959 步） · Moa 0/40

## ② 大航海时代 4 硬币游戏 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 两种硬币游戏（留下 1 枚硬币·移动硬币） | — |
| 2 | 算盘宝与留下 1 枚硬币 | 设定起始数量、选择先手，Haru 的提示 |
| 3 | 从后往前推（博弈树） | 1～25 枚的胜负表，AI 判断角（先手一定有利？） |
| 4 | 自己下棋学习（Q 学习） | 1～1000 局的得分表，与算盘宝下 100 局 |
| 5 | 移动硬币 — 找出所有走法（广度优先搜索） | 亲手移动、各走法的布局、攻略文章校验 |
| 对决 | 用 Haru 10 局·Sia 100 局·Moa 1000 局培养的 AI 对战算盘宝 | 预测、对决 |

校验：输的位置 1, 5, 9, 13, 17, 21, 25 · 与算盘宝对战的平均胜利（10 个种子）10 局 16 / 100 局 90 / 300 局以上 100 · 移动硬币布局 10 种，最短 2 步 · 搜索摘要中的五步解法中第 2 步是废棋，第 4 步已经是银银金金金。

没有使用原作游戏的画面和人物图（只说明规则）。像素画提示词：`COVER_PROMPTS_ai_game_coin.md`

## ③ 大航海时代 2 骰子 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 五颗骰子扑克（三位玩家，可重掷一次），牌型表 | — |
| 2 | 酒馆桌上的三个人 | 与算盘宝和果蝇对战，Haru 的提示（精确获胜概率） |
| 3 | 数完所有情况 | 数出7,776种，AI判断角（牌型按珍贵顺序？） |
| 4 | 选择重掷的骰子（完全枚举） | 各局面保留时的获胜概率 |
| 5 | 掷着估计（蒙特卡洛） | 各掷10·100·1,000次与正确线比较 |
| 对决 | 感觉 · 30 次 · 300 次 · 数完所有情况 | 同样 200 局，期望胜率 |

验算（固定种子1,500局，期望胜率）：凭感觉33.4% · 30次33.2% · 300次35.4% · 全部计数35.7%。首掷牌型情况数 6·150·300·240·1,200·1,800·3,600·480（顺子 < 葫芦，无对子 < 一对）。

## ④ 大航海时代 2 二十一点 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 只有要牌与停牌的二十一点（庄家 17 停牌，无限牌组） | — |
| 2 | 与庄家算盘宝玩一局 | Haru 的提示（两种期望值） |
| 3 | 看庄家 | 各庄家明牌下的最终结果分布 |
| 4 | 期望值表（贝尔曼） | 要牌·停牌表，AI 判断角（16 点一定停牌？） |
| 5 | 玩过后取平均（蒙特卡洛学习，开始探索） | 学习 1 千、1 万、10 万局，与正确答案表比较 |
| 对决 | 模仿庄家 · 绝不爆牌 · 学会的表 | 同样 2 万局，累计筹码图 |

校验：庄家明牌 6 时爆牌概率 42.3% · 每局平均最好的表 −2.42%，模仿庄家 −5.67%，绝不爆牌 −9.07% · 10 万局学习的表与正确答案一致 192/200（5 个种子平均）。

## ⑤ 史莱姆赛跑 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 研究室史莱姆赛场（5 只、状态、固定赔率），多臂老虎机问题 | — |
| 2 | 亲自加油 | 比赛画面，Haru 的记录表 |
| 3 | 探索与利用（ε-贪心） | ε 0·0.1·0.3，打开真实份额，AI 判断角（只选人气最高的？） |
| 4 | 给奖励（UCB） | 三种方法 × 20次 × 1,000场比赛 |
| 5 | 看状态再选（上下文赌博机） | （史莱姆 × 状态）15 种的平均 |
| 对决 | 只选 Mallang · ε-贪心 · 看状态选择 | 同一1,000场比赛，饼干收支图 |

验算（20万场比赛）：返还份额 软糖 0.83 · 萌萌 1.06（唯一超过1）· 1,000次找到萌萌 UCB 14/20，ε-贪心 9/20，无探索 4/20 · 饼干收支 看状态 +202，软糖只押 −157。

没有使用原作游戏的画面和人物（③④ KOEI《大航海时代 2》，⑤ NC SOFT《天堂》的史莱姆和 NPC）（只说明规则与框架，用练习筹码与饼干代替金钱）。画面是用 Genspark 制作的像素画（封面·背景·精灵·结果场景，通过 `build/import_art.py` 转换为 WebP），画面提示词：`COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## 修改内容
- v1.7（2026-11-27）：③·④·⑤ 加入像素画——封面与目录缩略图，骰子桌与骰子图，二十一点牌桌·庄家算盘宝表情·牌背，史莱姆赛场（按画面调整赛道和终点线位置）·五只史莱姆（含跳跃画面），三篇结果场景（build/game.js 的结果遮罩）。整理手机屏幕的桌面布局。售票处画面因网格图案问题暂缓。
- v1.6（2026-11-27）：新增 ③ 大航海时代 2 骰子 · ④ 大航海时代 2 二十一点 · ⑤ 史莱姆赛跑（强化学习），目录卡片增至 3 张（迷宫为 ⑥ 筹备中），音效（骰子、卡牌、史莱姆、起跑），公共 build/game.js·game.css·kgcommon.py，校验 code/check_dice·blackjack·slime.js，Genspark 画面提示词 3 份。临时封面在画面完成后自动切换。
- v1.5（2026-11-22）：简易讲解版（ai-lab-extend）——①·② 助手公式框 6 个改为“用话说 → 用图看 → 用数字试一次 → 用公式写（可折叠）”的顺序。屏幕上直接显示的公式 ① 36→3 处，② 23→2 处（不含棋盘大小标记，code/formula_count.py）。把 30 秒复习和碗的步骤中的计算式改为文字描述。测验题数和知识索引节点数不变。
- v1.4（2026-11-21）：加入音效（build/sfx.js，无需音频文件，用 Web Audio 生成）——② 硬币叮当、算盘宝思考/慌张、硬币滑动、成功、胜利号角，以及悲壮的游戏结束音；① 放置数字音、违规蜂鸣、完成号角、赛跑结果音。加入音效开/关按钮（记在浏览器中）。
- v1.3 (2026-11-21):② 硬币游戏像素画已加入——封面、一枚硬币留存游戏画面（港口酒馆、算盘宝、对话窗口、玩家哈鲁/西娅/茉雅选择、结果场景）、硬币移动桌面画面（金币、银币滑动移动），以及目录卡片缩略图。
- v1.2 (2026-11-21):① 数独像素画封面及场景两张（做碗、蕾丝）已加入，目录卡片缩略图已更换。
- v1.1 (2026-11-21):② 大航海时代4硬币游戏已加入；目录③迷宫（准备中）已移动；①整理结尾添加了②的链接。公共解说框样式已分离至 build/page.css。
- v1.0 (2026-11-21):系列目录及①数独首次公开。

---

<a id="ja"></a>

# AIで解くゲームシリーズ

研究室の仲間ハル・シア・モアがプレイヤーになってゲームを実際に解き、AIが同じゲームをどう解くかを追いかける研究室解説シリーズです。

- シリーズ目次: https://adminmrobo.github.io/ai_game_lab/index.ja.html
- 執筆: アン・サンソン (株式会社M-Robo 代表) · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 編 | ゲーム | 主題 | ページ |
|---|---|---|---|
| ① | スドク | AIはスドクをどう解くのか？ — エネルギーモデル(器づくり・ボール転がし) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | 大航海時代4 コインゲーム | AIは必勝法をどう見つけるのか？ — 後ろから考える(ゲーム木)・自分で打ちながら学ぶ(Q学習)・すべての手を探す(幅優先探索) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | 大航海時代2 ダイス | AIは確率でどう選ぶのか？ — すべての場合を数える(場合の数)・転がして見当をつける(モンテカルロ) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | 大航海時代2 ブラックジャック | AIはカードを引くか止めるかをどう決めるのか？ — ディーラーを見抜く・期待値表(ベルマン)・やってみて平均を取る(モンテカルロ学習) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | スライムレース(リネージュのスライム競争場をアレンジ) | 強化学習は知らない確率をどう学ぶのか？ — 探索と活用(ε-greedy)・おまけをあげる(UCB)・状態を見て選ぶ(文脈バンディット) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | 迷路 | 準備中 | — |

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合にその言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## フォルダ
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## ビルドと検算
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① スドク — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | スドクはどんなゲームか | 4×4の練習盤、9×9の易しい・普通 |
| 2 | ペナルティを数える | ペナルティの虫眼鏡 |
| 3 | 器の形にする | 空きマス2〜6個の盤のすべての答えを、ペナルティの高さで立てる |
| 4 | なぜ「エネルギー」なのか | ボールを置いてみる |
| 5 | 器づくり(学習) | ペナルティ表を学ぶ |
| 6 | ボール転がし(推論) | 揺らしの調整、AI判断コーナー |
| レース | ハル 0 · シア 0.45 · モア 0.9 | 予測、レース、10回ずつ回してみる |

元の論文: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

検算(種を固定した40回): ハル 40回すべて小さな窪みに閉じ込め · シア 40/40成功(平均959歩) · モア 0/40

## ② 大航海時代4 コインゲーム — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | コインゲーム2種類(コインを1枚残す・コインを動かす) | — |
| 2 | 主判ボットとコインを1枚残す | 開始枚数・先攻の選び方、ハルのヒント |
| 3 | 後ろから考える(ゲーム木) | 1〜25枚の勝敗表、AI判断コーナー(先攻は必ず有利?) |
| 4 | 自分で打ちながら学ぶ(Q学習) | 点数表1〜1000回、主判ボットと100回 |
| 5 | コインを動かす — すべての手を探す(幅優先探索) | 自分で動かす、手ごとの配置、攻略記事の検算 |
| 対決 | ハル10回 · シア100回 · モア1000回で育てたAI 対 主判ボット | 予測、対決 |

検算: 負ける位置 1, 5, 9, 13, 17, 21, 25 · 主判ボット相手の平均勝利(種10個) 10回16 / 100回90 / 300回以上100 · コインを動かす配置10通り、最短2手 · 検索要約の5手の解説は2手目が無駄手、4手目で既に銀銀金金金。

原作ゲームの絵・人物絵は使っていません(ルールのみ説明)。ピクセルアートの指示文: `COVER_PROMPTS_ai_game_coin.md`

## ③ 大航海時代2 ダイス — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | サイコロ5個のポーカー(3人、1回振り直し)、役の表 | — |
| 2 | 酒場のテーブルの3人 | 主判ボット・ショウジョウバエ研究員と対戦、ハルのヒント(正確な勝率) |
| 3 | すべての場合を数える | 7,776通りを数える、AI判断コーナー(役は貴重な順?) |
| 4 | 振り直すサイコロを選ぶ(完全列挙) | 場面ごとに残すたびの勝率 |
| 5 | 転がして見当をつける(モンテカルロ) | 10・100・1,000回ずつ転がし、正解の線と比べる |
| 対決 | 勘 · 30回 · 300回 · すべての場合を数える | 同じ200戦、期待勝率 |

検算(種を固定した1,500戦、期待勝率): 勘 33.4% · 30回 33.2% · 300回 35.4% · すべての場合を数える 35.7%。最初の振りの役の場合の数 6・150・300・240・1,200・1,800・3,600・480(ストレート < フルハウス、ノーペア < ワンペア)。

## ④ 大航海時代2 ブラックジャック — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | 引く・止めるだけのブラックジャック(ディーラーは17で止まる、無限デッキ) | — |
| 2 | ディーラーの主判ボットと1ゲーム | ハルのヒント(二つの期待値) |
| 3 | ディーラーを見抜く | ディーラーのカードごとの最終結果の分布 |
| 4 | 期待値表(ベルマン) | 引く・止める表、AI判断コーナー(16なら必ず止める?) |
| 5 | やってみて平均を取る(モンテカルロ学習、探索スタート) | 1千・1万・10万ゲームの学習、正解の表と比べる |
| 対決 | ディーラーのまね · 絶対にバーストしない · 覚えた表 | 同じカード2万ゲーム、累積チップのグラフ |

検算: ディーラー6のときバーストする確率 42.3% · 1ゲームあたりの平均が最も良い表 −2.42%、ディーラーのまね −5.67%、バーストしない −9.07% · 10万ゲーム学習の表の正解一致 192/200(種5個の平均)。

## ⑤ スライムレース — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | 研究室のスライム競争場(5匹、状態、固定オッズ)、多腕スロットマシンの問題 | — |
| 2 | 自分で応援する | レースの画面、ハルの記録表 |
| 3 | 探索と活用(ε-greedy) | ε 0・0.1・0.3、本当の取り分を開いてみる、AI判断コーナー(人気のスライムだけ?) |
| 4 | おまけをあげる(UCB) | 3つの方法 × 20回 × 1,000回のレース |
| 5 | 状態を見て選ぶ(文脈バンディット) | (スライム × 状態)15通りの平均 |
| 対決 | モンモンだけ · ε-greedy · 状態を見て | 同じ1,000回のレース、クッキーの収支グラフ |

検算(20万回のレース): 返ってくる取り分 モンモン 0.83 · モンゴ 1.06(唯一1を超える) · 1,000回でモンゴを見つけた率 UCB 14/20、ε-greedy 9/20、探索なし 4/20 · クッキーの収支 状態を見る +202、モンモンだけ −157。

原作ゲームの絵・人物(③④ KOEI『大航海時代2』、⑤ NCSOFT『リネージュ』のスライムとNPC)は使っていません(ルールや枠組みのみ説明、お金の代わりに練習チップ・クッキー)。絵はGensparkで作ったピクセルアート(表紙・背景・スプライト・結果の場面、`build/import_art.py`でWebP変換)、絵の指示文: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## 修正内容
- v1.7 (2026-11-27): ③・④・⑤ のピクセルアートを反映 — 表紙・目次サムネイル、ダイスのテーブルとサイコロの絵、ブラックジャックのカードのテーブル・ディーラー主判ボットの表情・カードの裏面、スライム競争場(絵に合わせてレーン・ゴールラインを配置)・スライム5匹(跳ねる絵を含む)、3編の結果の場面(build/game.jsの結果の覆い)。スマホ画面のテーブル配置を整理。窓口の絵は格子模様の問題で保留。
- v1.6 (2026-11-27): ③ 大航海時代2 ダイス · ④ 大航海時代2 ブラックジャック · ⑤ スライムレース(強化学習) を追加、目次カード3枚(迷路は⑥ 準備中)、効果音(サイコロ・カード・スライム・スタート)、共通の build/game.js · game.css · kgcommon.py、検算 code/check_dice・blackjack・slime.js、Gensparkの絵の指示文3種。仮の表紙は絵が来たら自動で切り替わる。
- v1.5 (2026-11-22): やさしい説明版(ai-lab-extend) — ①・② 助手の数式箱6つを「言葉で言うと → 図で見る → 数字で一度 → 式で書くと(折りたたみ)」の順に書き直し。画面にすぐ見える数式表示 ① 36→3か所、② 23→2か所(盤の大きさの表記を除く、code/formula_count.py)。30秒復習・器の段階の計算式を言葉に変えた。クイズ数・知識索引のノード数はそのまま。
- v1.4 (2026-11-21): 効果音を追加(build/sfx.js、音源ファイルなしでWeb Audioにより生成) — ② コインのチャリン・主判ボットの考え中/動揺・コインのすべり・成功・勝利のファンファーレ・無残なゲームオーバー、① 数字を置く音・ルール違反のブザー・完成のファンファーレ・レースの結果。効果音のオン/オフボタン(ブラウザに記憶)。
- v1.3 (2026-11-21): ② コインゲームのピクセルアート反映 — 表紙、1枚残しゲームの画面（港の酒場・アバボット・会話ウィンドウ・プレイヤーのハル／シア／モア選択・結果場面）、コイン移動テーブルの画面（金貨・銀貨がすべって移動）、目次カードのサムネイル。
- v1.2 (2026-11-21): ① 数独のピクセルアート表紙・場面2枚（器づくり、レース）を反映、目次カードのサムネイルを差し替え。
- v1.1 (2026-11-21): ② 大航海時代4のコインゲームを追加、目次 ③ 迷路（準備中）へ移動、① 整理の最後に ② へのリンク。共通の解説ボックスのスタイルを build/page.css に分離。
- v1.0 (2026-11-21): シリーズの目次と ① 数独の初公開。

---

<a id="uz"></a>

# AI bilan oʻynab oʻrganing seriyasi

Laboratoriya a’zolari Haru, Sia va Moa o‘yinchi sifatida o‘yinni o‘zlari yechadi, sun’iy intellekt xuddi shu o‘yinni qanday yechishini kuzatadi — laboratoriya sharhi seriyasi.

- Seriya mundarijasi: https://adminmrobo.github.io/ai_game_lab/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Qism | O‘yin | Mavzu | Sahifa |
|---|---|---|---|
| ① | Sudoku | Sun’iy intellekt sudokuni qanday yechadi? — Energiya modeli (idish yasash · to‘p dumalatish) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | Dengiz asri 4 tanga o‘yini | Sun’iy intellekt g‘alaba yo‘lini qanday topadi? — Orqadan hisoblash (o‘yin daraxti) · o‘zini o‘zi o‘ynab o‘rganish (Q-o‘rganish) · barcha yurishlarni topish (kenglik bo‘yicha qidirish) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | Dengiz asri 2 zar o‘yini | Sun’iy intellekt ehtimollikni qanday tanlaydi? — barcha holatlarni sanash (kombinatorika) · tashlab baholash (Monte-Karlo) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | Dengiz asri 2 blekjek | Sun’iy intellekt olish yoki to‘xtashni qanday hal qiladi? — dilerni hisoblash · qiymatlar jadvali (Bellman) · o‘ynab o‘rtacha olish (Monte-Karlo o‘rganish) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | Shilimshiq poygasi (Lineage shilimshiq poyga maydonidan moslashtirilgan) | Mustahkamlovchi o‘rganish noma’lum ehtimollikni qanday o‘rganadi? — izlash va foydalanish (ε-ochko‘z) · bonus berish (UCB) · holatga qarab tanlash (kontekstli bandit) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | Labirint | Tayyorlanmoqda | — |

## Til

Bu seriya asl koreys nusxasi va 6 ta tilda ko‘rinishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxati yoki pastki o‘ng burchakdagi 🌐 belgidan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreys sahifasiga birinchi marta kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi nusxaga o‘tiladi. Tarjima manzili orqali kirsangiz, o‘sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, shu tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Papka
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## Yig‘ish va tekshirish
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① Sudoku — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Sudoku qanday o‘yin | 4×4 mashq taxtasi, 9×9 oson va o‘rta |
| 2 | Jarimalarni sanash | Jarima ko‘zoynagi |
| 3 | Idish shaklida yasash | 2–6 bo‘sh joyli taxtaning barcha javoblarini jarima balandligida qurish |
| 4 | Nega "energiya" | To‘p qo‘yib ko‘ring |
| 5 | Idish yasash (o‘rganish) | Jarimalar jadvalini o‘rganish |
| 6 | To‘p dumalatish (xulosa) | Silkitishni sozlash, AI qaror burchagi |
| Poyga | Haru 0 · Sia 0,45 · Moa 0,9 | Bashorat, poyga, 10 martadan aylantirib ko‘rish |

Asosiy maqola: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

Tekshiruv (urug‘ qotirilgan 40 o‘yin): Haru 40 tasi kichik chuqurchada qoldi · Sia 40/40 muvaffaqiyat (o‘rtacha 959 qadam) · Moa 0/40

## ② Dengiz asri 4 tanga o‘yini — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Tanga o‘yinining ikki turi (1 tanga qoldirish · tanga ko‘chirish) | — |
| 2 | Ajdarbot va 1 tangani qoldirish | Boshlang‘ich sonini va birinchi yurishni tanlash, Haruning maslahati |
| 3 | Orqadan hisoblash (o‘yin daraxti) | 1–25 tanga g‘alaba/mag‘lubiyat jadvali, AI qaror burchagi (birinchi yurish doim foydalimi?) |
| 4 | O‘zini o‘ynab o‘rganish (Q-o‘rganish) | 1–1000 o‘yin ball jadvali, Ababot bilan 100 o‘yin |
| 5 | Tanga ko‘chirish — barcha yurishlarni topish (kenglik bo‘yicha qidirish) | Qo‘lda ko‘chirish, har yurishning joylashuvi, maqola tekshiruvi |
| Duel | Haru 10 o‘yin · Sia 100 o‘yin · Moa 1000 o‘yin bilan o‘rgatilgan AI va Ababot | Bashorat, duel |

Tekshiruv: yutqazadigan joylar 1, 5, 9, 13, 17, 21, 25 · Ababotga qarshi o‘rtacha g‘alaba (10 urug‘) 10 o‘yin 16 / 100 o‘yin 90 / 300 va undan ko‘p 100 · tanga ko‘chirish 10 xil joylashuv, eng qisqa 2 yurish · qidiruv xulosasidagi besh yurish yechimi 2-yurishda behuda, 4-yurishda oltin-oltin-oltin-kumush-kumush allaqachon.

Asl o‘yin rasmlari va qahramon rasmlari ishlatilmagan (faqat qoidalar tushuntirilgan). Piksel-art ko‘rsatma: `COVER_PROMPTS_ai_game_coin.md`

## ③ Dengiz asri 2 zar o‘yini — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Besh zarli poker (uch kishi, bir marta qayta tashlash), hadlar jadvali | — |
| 2 | Port stolidagi uch kishi | Ababot va chivinlar bilan o‘yin, Haruning maslahati (aniq g‘alaba ehtimoli) |
| 3 | Barcha holatlarni sanash | 7 776 ta holatni sanash, AI hukm burchagi (kombinatsiyalar qadri?) |
| 4 | Qayta tashlanadigan zarlarni tanlash (to‘liq sanash) | Har bir qoldirish holatining g‘alaba ehtimoli |
| 5 | Tashlab baholash (Monte-Karlo) | 10·100·1 000 marta tashlab, toʻgʻri chiziq bilan solishtirish |
| Duel | His · 30 marta · 300 marta · barcha holatlarni sanash | Bir xil 200 o‘yin, kutilgan g‘alaba foizi |

Tekshiruv (urugʻ belgilangan 1 500 oʻyin, kutilgan gʻalaba ulushi): sezgi 33,4% · 30 marta 33,2% · 300 marta 35,4% · hamma holatni sanash 35,7%. Birinchi tashlash kombinatsiyalari soni 6·150·300·240·1 200·1 800·3 600·480 (strit < fulhaus, yuqori juftlik < juftlik).

## ④ Dengiz asri 2 blekjek — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Faqat olish va to‘xtash bilan blekjek (diler 17da to‘xtaydi, cheksiz deck) | — |
| 2 | Diler AbaBot bilan bir oʻyin | Haruning maslahati (ikki kutilgan qiymat) |
| 3 | Dilerni hisoblash | Diler kartasiga qarab yakuniy natijalar taqsimoti |
| 4 | Qiymatlar jadvali (Bellman) | Olish/to‘xtash jadvali, AI qaror burchagi (16 bo‘lsa doim to‘xtashmi?) |
| 5 | O‘ynab o‘rtacha olish (Monte-Karlo o‘rganish, izlashni boshlash) | 1ming · 10ming · 100ming o‘yin o‘rganish, to‘g‘ri jadval bilan solishtirish |
| Duel | Dilerga taqlid · hech qachon ortiqcha ketmaslik · o‘rgangan jadval | Bir xil 20 000 o‘yin, yig‘ilgan chip grafigi |

Tekshiruv: diler 6 bo‘lganda ortiqcha ketish ehtimoli 42,3% · bir o‘yin o‘rtacha eng yaxshi jadval −2,42%, diler taqlidi −5,67%, ortiqcha ketmaslik −9,07% · 100 ming o‘yin o‘rgangan jadval to‘g‘ri javobi 192/200 (5 urug‘ o‘rtachasi).

## ⑤ Shilimshiq poygasi — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Laboratoriya shilimshiq poyga maydoni (5 shilimshiq, holat, belgilangan koeffitsiyent), ko‘p yo‘lli slot masalasi | — |
| 2 | Oʻzingiz qoʻllab-quvvatlang | Poyga ekrani, Haruning yozuv jadvali |
| 3 | Izlash va foydalanish (ε-ochko‘z) | ε 0 · 0,1 · 0,3, haqiqiy ulushni ochish, AI qaror burchagi (faqat mashhur shilimshiqmi?) |
| 4 | Bonus berish (UCB) | Uch usul × 20 marta × 1 000 poyga |
| 5 | Holatga qarab tanlash (kontekstli bandit) | (shilimshiq × holat) 15 xil o‘rtacha |
| Duel | Faqat Yumshoq · ε-ochko‘z · holatga qarab | Bir xil 1 000 poyga, kuki balansi grafigi |

Tekshiruv (200 000 poyga): qaytariladigan ulush Yumshoq 0,83 · Moʻngʻiloy 1,06 (yagona 1 dan katta) · 1 000 poyada Moʻngʻiloyni topish UCB 14/20, ε-ochgʻgʻ 9/20, tajribasiz 4/20 · kuki balansi holatni koʻrish +202, faqat Yumshoq −157.

Asl o‘yin rasmlari va qahramonlari (③④ KOEI «Dengiz asri 2», ⑤ NCsoft «Lineage» shilimshiqlari va NPClari) ishlatilmagan (faqat qoidalar va shakl tushuntirilgan, pul o‘rniga o‘quv chiplari va kukilar). Rasmlar Genspark bilan yaratilgan piksel-art (muqova, fon, sprite, natija sahnalari, `build/import_art.py` bilan WebP), rasm ko‘rsatmalari: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## Tuzatilgan joylar
- v1.7 (2026-11-27): ③·④·⑤ piksel-art joriy etildi — muqova va mundarija miniatyuralari, zar stoli va zar rasmlari, blekjek kartalar stoli, diler Ababot ifodasi va karta orqasi, shilimshiq poyga maydoni (rasmga mos yo‘laklar va finish chizig‘i), besh shilimshiq (sakrash rasmi bilan), uchala o‘yin natija sahnalari (build/game.js dagi natija qopqog‘i). Telefon ekranida stol joylashuvi tartibga keltirildi. Kassa rasmi to‘r naqshli muammo tufayli kechiktirildi.
- v1.6 (2026-11-27): ③ Dengiz asri 2 zar o‘yini · ④ Dengiz asri 2 blekjek · ⑤ Shilimshiq poygasi (kuchaytirilgan o‘rganish) qo‘shildi, mundarijada 3 karta (labirint ⑥ tayyorlanmoqda), ovoz effektlari (zar, karta, shilimshiq, start), umumiy build/game.js · game.css · kgcommon.py, tekshiruv code/check_dice · blackjack · slime.js, Genspark rasm ko‘rsatmalari 3 ta. Vaqtinchalik muqova rasm tayyor bo‘lganda avtomatik almashadi.
- v1.5 (2026-11-22): oson tushuntirish varianti (ai-lab-extend) — ①·② da yordamchi formula qutilari 6 ta qayta yozildi: 'so‘z bilan → rasmda ko‘rish → raqam bilan bir marta → formula bilan yozish (yig‘iladi)' tartibida. Ekranda ko‘rinadigan formulalar ①: 36→3 joy, ②: 23→2 joy (taxta o‘lchami yozuvi bundan mustasno, code/formula_count.py). 30 soniyalik takrorlash va idish bosqichidagi hisoblash formulalari so‘z bilan almashtirildi. Savollar soni va bilim indeksi tugunlari o‘zgarmadi.
- v1.4 (2026-11-21): ovoz effektlari qo‘shildi (build/sfx.js, audio fayl yo‘q, Web Audio bilan yaratilgan) — ② tanga jiringlashi, Ababot fikrlashi/xavotiri, tanga sirpanishi, muvaffaqiyat, g‘alaba fanfari, achchiq mag‘lubiyat; ① raqam qo‘yish, qoida buzilishi signali, to‘liq yechim fanfari, poyga natijasi. Ovozni yoqish/o‘chirish tugmasi (brauzerda eslab qolinadi).
- v1.3 (2026-11-21): ② Qirqqa o'yin piksel-san'ati qo'shildi — muqova, bitta tanga qoldirish o'yini ekrani (portdagi meyxona, AbaBot, muloqot oynasi, o'yinchi tanlash — Haru/Sia/Moa — va natija sahnasi), tangalarni ko'chirish stoli ekrani (oltin va kumush tangalar siljiydi), mundarija kartasi miniatyurasi.
- v1.2 (2026-11-21): ① Sudoku piksel-san'atli muqova va 2 ta sahna (idish yasash, poyga) qo'shildi; mundarija kartasi miniatyurasi almashtirildi.
- v1.1 (2026-11-21): ② Buyuk dengiz sayohati 4 tanga o'yini qo'shildi; mundarija ③ labirintga (tayyorlanmoqda) ko'chirildi; ① oxiriga ② ga havola qo'shildi. Umumiy izoh qutisi uslubi build/page.css ga ajratildi.
- v1.0 (2026-11-21): Seriya mundarijasi va ① Sudoku birinchi marta ochildi.

---

<a id="ru"></a>

# Серия «Игры с ИИ»

В этой серии научная лаборатория: Ха-ру, Сия и Моа играют в игры сами, а затем показываются, как ИИ играет в ту же игру.

- Оглавление серии: https://adminmrobo.github.io/ai_game_lab/index.ru.html
- Автор: Ан Сансун (генеральный директор M-Robo) · [о авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Выпуск | Игра | Тема | Страница |
|---|---|---|---|
| ① | Судоку | Как ИИ решает судоку? — модель энергии (лепка чаши · катание шарика) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | Монетная игра из «Пиратов Великой эпохи 4» | Как ИИ находит выигрышную стратегию? — рассуждение с конца (дерево игры) · обучение через самоигру (Q-обучение) · перебор всех ходов (поиск в ширину) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | Кости из «Пиратов Великой эпохи 2» | Как ИИ выбирает по вероятности? — подсчёт всех случаев · прикидка броском (Монте-Карло) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | Блэкджек из «Пиратов Великой эпохи 2» | Как ИИ решает, брать карту или нет? — анализ дилера · таблица ожидаемых значений (Беллман) · обучение на опыте (Монте-Карло) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | Гонка слаймов (адаптация трассы слаймов из «Lineage») | Как обучение с подкреплением учится неизвестным вероятностям? — исследование и использование (ε-жадность) · бонус за неизвестное (UCB) · выбор по состоянию (контекстный бандит) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | Лабиринт | В разработке | — |

## Язык

Эта серия доступна на корейском оригинале и на шести иностранных языках.

- Как выбрать: в меню наверху выберите язык в 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Адрес переводной версии открывается без перехода.
- Добавьте `?lang=en`, как в примере, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Папка
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## Сборка и проверка
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① Судоку — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Что такое судоку | Тренировочная доска 4×4, 9×9 лёгкая и обычная |
| 2 | Подсчёт штрафов | Лупа штрафов |
| 3 | Лепка чаши | Все ответы для досок с 2–6 пустыми ячейками — как высоты чаши |
| 4 | Почему «энергия» | Пусти шарик |
| 5 | Лепка чаши (обучение) | Учим таблицу штрафов |
| 6 | Катание шарика (вывод) | Настройка встряски, блок «ИИ решает» |
| Гонка | Ха-ру 0 · Сия 0.45 · Моа 0.9 | Прогноз, гонка, 10 раундов |

Основная статья: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

Проверка (фиксированный seed, 40 раундов): Ха-ру 40 из 40 застряли в маленькой яме · Сия 40/40 успех (в среднем 959 шагов) · Моа 0/40

## ② Монетная игра из «Пиратов Великой эпохи 4» — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Две монетные игры (оставить 1 монету · передвинуть монеты) | — |
| 2 | Джуфбот и монетная игра «оставь одну» | Выбор количества монет и первого хода, совет Ха-ру |
| 3 | Рассуждение с конца (дерево игры) | Таблица побед/поражений для 1–25 монет, блок «ИИ решает» (первый ход всегда выгоден?) |
| 4 | Обучение через самоигру (Q-обучение) | Таблица очков за 1–1000 партий, Джуфбот и 100 партий |
| 5 | Передвинуть монеты — перебор всех ходов (поиск в ширину) | Ручной ход, расстановка по ходам, проверка по статье |
| Поединок | ИИ, обученный Ха-ру (10 партий), Сией (100) и Моа (1000), против Джуфбота | Прогноз, поединок |

Проверка: проигрышные позиции 1, 5, 9, 13, 17, 21, 25 · средняя победа против Джуфбота (10 семян) 10 партий 16 / 100 партий 90 / 300 и более 100 · расстановка «передвинуть монеты», 10 вариантов, минимум 2 хода · в пятиходовом решении из поиска второй ход — пустой, и на четвёртом уже «ёёё».

Оригинальные игровые картинки и изображения персонажей не использовались (только описание правил). Промпт для пиксель-арта: `COVER_PROMPTS_ai_game_coin.md`

## ③ Кости из «Пиратов Великой эпохи 2» — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Покер с пятью костями (три игрока, одна переброска), таблица комбинаций | — |
| 2 | Три игрока за столом | Игра с Джуфботом и Ко-Ко, совет Ха-ру (точная вероятность) |
| 3 | Подсчёт всех случаев | Перебор 7 776 исходов, блок ИИ-решения (старшинство комбинаций?) |
| 4 | Выбор, какие кости перебросить (полный перебор) | Вероятность победы при каждом варианте оставить кости |
| 5 | Прикидка броском (Монте-Карло) | Бросаем по 10, 100, 1 000 раз и сравниваем с правильным ответом |
| Поединок | Чутьё · 30 раз · 300 раз · подсчёт всех случаев | 200 одинаковых партий, ожидаемый процент побед |

Проверка (фиксированное зерно, 1 500 партий, ожидаемый шанс): интуиция 33.4% · 30 раз 33.2% · 300 раз 35.4% · перебор всех 35.7%. Число исходов первого броска по комбинациям: 6·150·300·240·1 200·1 800·3 600·480 (стрит < фулл-хаус, старшая карта < одна пара).

## ④ Блэкджек из «Пиратов Великой эпохи 2» — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Блэкджек только с «взять» и «стоп» (дилер берёт до 17, колода бесконечная) | — |
| 2 | Партия с дилером Джуфботом | Совет Ха-ру (два ожидаемых значения) |
| 3 | Анализ дилера | Распределение итогов по карте дилера |
| 4 | Таблица ожидаемых значений (Беллман) | Таблица «взять/стоп», блок «ИИ решает» (при 16 всегда стоп?) |
| 5 | Обучение на опыте (Монте-Карло, начало исследования) | Обучение на 1 тыс., 10 тыс. и 100 тыс. раздачах, сравнение с эталонной таблицей |
| Поединок | Имитация дилера · никогда не перебор · выученная таблица | 20 000 одинаковых раздач, график накопленных фишек |

Проверка: при карте дилера 6 перебор 42.3% · средний лучший итог −2.42% за раздачу, имитация дилера −5.67%, без перебора −9.07% · таблица после 100 тыс. раздач совпадает с эталоном в 192/200 (среднее по 5 семенам).

## ⑤ Гонка слаймов — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Лаборатория слаймов (5 слаймов, состояния, фиксированные выплаты), задача с многоруким бандитом | — |
| 2 | Ставить самому | Экран гонки, журнал Ха-ру |
| 3 | Исследование и использование (ε-жадность) | ε 0 · 0.1 · 0.3, раскрытие настоящих долей, блок «ИИ решает» (только популярный слайм?) |
| 4 | Бонус за неизвестное (UCB) | Три способа × 20 раз × 1 000 гонок |
| 5 | Выбор по состоянию (контекстный бандит) | Среднее по 15 вариантам (слайм × состояние) |
| Поединок | Только «Мянгиги» · ε-жадность · по состоянию | Одни и те же 1 000 гонок, график печенек |

Проверка (200 000 гонок): возвращаемая доля Мялыш 0.83 · Комочек 1.06 (единственный больше 1) · найден Комочек за 1 000 гонок: UCB 14/20, ε-жадный 9/20, без исследования 4/20 · доход в печеньках: выбор по состоянию +202, только Мялыш −157.

Оригинальные игровые картинки и персонажи (③④ KOEI «Пираты Великой эпохи 2», ⑤ NCsoft «Lineage» — слаймы и NPC) не использовались (только правила и структура, деньги заменены тренировочными фишками и кукисами). Картинки — пиксель-арт, созданный в Genspark (обложки, фон, спрайты, сцены результатов; конверсия в WebP — `build/import_art.py`). Промпты: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## Исправления
- v1.7 (2026-11-27): пиксель-арт для ③ ④ ⑤ — обложки и миниатюры оглавления, стол и кости в «Костях», карточные столы, рубашки карт и мимика дилера-Джуфбота в блэкджеке, трасса слаймов (дорожки и финиш по картинке), пять слаймов (включая прыжковые кадры), сцены результатов трёх игр (обложки результатов в build/game.js). Исправлена раскладка столов на мобильном. Картинка кассы отложена из-за сетки.
- v1.6 (2026-11-27): добавлены ③ Кости «Пиратов Великой эпохи 2», ④ Блэкджек «Пиратов Великой эпохи 2», ⑤ Гонка слаймов (обучение с подкреплением); в оглавлении три карточки (лабиринт — ⑥ в разработке), звуки (кости, карты, слаймы, старт), общие build/game.js·game.css·kgcommon.py, проверки code/check_dice·blackjack·slime.js, три промпта для Genspark. Временная обложка заменится автоматически, когда появятся картинки.
- v1.5 (2026-11-22): облегчённая версия (ai-lab-extend) — шесть блоков формул ассистента в ① и ② переписаны в порядке «словами → картинкой → на числах → формулой (свёрнуто)». Формулы, видимые сразу на экране: ① 36→3, ② 23→2 (без обозначений размера доски, code/formula_count.py). Расчёты в 30-секундном повторении и на этапах чаши переписаны словами. Число тестов и узлов Указателя знаний не изменилось.
- v1.4 (2026-11-21): добавлены звуки (build/sfx.js, без звуковых файлов, через Web Audio) — ② звон монет, ИИ думает/растерян, скольжение монет, успех, фанфары победы, трагичный конец; ① звук установки числа, сигнал нарушения, фанфары при заполнении, результат гонки. Кнопка включения/выключения звука (запоминается в браузере).
- v1.3 (2026-11-21): ② Пиксельная графика игры с монетами — обложка, экран игры «Оставить 1 монету» (портовая таверна, АбаБот, окно диалога, выбор игроков Хару/Сия/Моа, сцена результата), экран стола «Перенос монет» (золотые и серебряные монеты скользят при перемещении), миниатюры карточек оглавления.
- v1.2 (2026-11-21): ① Пиксельная обложка судоку и две сцены (создание миски, гонки) обновлены, миниатюра карточки оглавления заменена.
- v1.1 (2026-11-21): ② Добавлена игра с монетами «Эпоха великих открытий 4», в оглавлении ③ Лабиринт (в разработке) перенесён, ① в конце раздела добавлена ссылка на ②. Стиль общих блоков пояснений вынесен в build/page.css.
- v1.0 (2026-11-21): Оглавление серии и первая публикация ① Судоку.

---

<a id="vi"></a>

# Loạt game với AI

Đây là loạt giải thích trong phòng thí nghiệm, nơi Haru, Sia và Moa, các thành viên trong phòng, trực tiếp chơi và theo dõi cách AI giải cùng game.

- Mục lục loạt: https://adminmrobo.github.io/ai_game_lab/index.vi.html
- Bài viết: Ahn Sangsun (Giám đốc (Công ty) M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Phần | Trò chơi | Chủ đề | Trang |
|---|---|---|---|
| ① | Sudoku | AI giải sudoku như thế nào? — Mô hình năng lượng (nặn bát · lăn bóng) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | Game đồng xu Đại hàng hải 4 | AI tìm nước thắng như thế nào? — Tính ngược từ cuối (cây trò chơi) · Tự chơi để học (học Q) · Tìm mọi nước (tìm theo chiều rộng) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | Xúc xắc Đại hàng hải 2 | AI chọn theo xác suất như thế nào? — Đếm mọi trường hợp (số trường hợp) · Gieo thử để ước lượng (Monte Carlo) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | Blackjack Đại hàng hải 2 | AI quyết định rút hay dừng như thế nào? — Suy từ phía nhà cái · Bảng kỳ vọng (Bellman) · Chơi rồi lấy trung bình (Monte Carlo học) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | Đua slime (phỏng theo trường đua slime Lineage) | Học tăng cường học xác suất chưa biết như thế nào? — Thăm dò và khai thác (ε-tham lam) · Thưởng thêm (UCB) · Xem trạng thái rồi chọn (bandit ngữ cảnh) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | Mê cung | Đang chuẩn bị | — |

## Ngôn ngữ

Loạt này có bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn từ hộp 🌐 Ngôn ngữ ở menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Khi vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` (ví dụ) vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Thư mục
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## Build và kiểm tra
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① Sudoku — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Sudoku là game thế nào | Bảng luyện 4×4, 9×9 dễ · vừa |
| 2 | Đếm phạt | Kính lúp phạt |
| 3 | Dựng hình bát | Vẽ chồng độ cao phạt của mọi đáp án các bảng có 2 đến 6 ô trống |
| 4 | Vì sao gọi là "năng lượng" | Thả bóng thử |
| 5 | Nặn bát (học) | Học bảng phạt |
| 6 | Lăn bóng (suy luận) | Điều chỉnh lắc, mục AI phán đoán |
| Cuộc đua | Haru 0 · Sia 0,45 · Moa 0,9 | Dự đoán, đua, quay 10 ván |

Bài báo gốc: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

Kiểm tra (hạt giống cố định 40 ván): Haru 40/40 ván đều kẹt trong hố nhỏ · Sia 40/40 thành công (trung bình 959 bước) · Moa 0/40

## ② Game đồng xu Đại hàng hải 4 — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Hai game đồng xu (giữ 1 đồng xu · chuyển đồng xu) | — |
| 2 | AbaBot và trò để lại 1 đồng | Chọn số lượng ban đầu và người đi trước, lời gợi ý của Haru |
| 3 | Tính ngược từ cuối (cây trò chơi) | Bảng thắng thua 1~25 đồng, mục AI phán đoán (người đi trước luôn có lợi?) |
| 4 | Tự chơi để học (Q-learning) | Bảng điểm 1~1000 ván, AbaBot và 100 ván |
| 5 | Chuyển đồng xu — tìm mọi nước (tìm theo chiều rộng) | Tự chuyển, bố trí theo nước, kiểm tra bài hướng dẫn |
| Đối đầu | AI được luyện 10 ván của Haru · 100 ván của Sia · 1000 ván của Moa đấu với AbaBot | Dự đoán, đối đầu |

Kiểm tính: ô thua 1, 5, 9, 13, 17, 21, 25 · thắng trung bình trước AbaBot (10 hạt giống) 10 ván 16 / 100 ván 90 / từ 300 ván trở lên 100 · 10 cách xếp trò dời đồng xu, ngắn nhất 2 nước · lời giải năm nước trong phần tóm tắt tìm kiếm: nước thứ 2 là nước thừa, đến nước thứ 4 đã ra bạc bạc vàng vàng vàng.

Không dùng tranh và nhân vật của game gốc (chỉ mô tả luật). Hướng dẫn pixel art: `COVER_PROMPTS_ai_game_coin.md`

## ③ Xúc xắc Đại hàng hải 2 — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Poker năm xúc xắc của ba người (được gieo lại một lần), bảng bộ | — |
| 2 | Ba người ngồi quanh bàn quán rượu | Đấu với AbaBot và ếch ruồi, lời gợi ý của Haru (xác suất thắng chính xác) |
| 3 | Đếm mọi trường hợp | Đếm 7.776 trường hợp, mục AI phán đoán (bộ bài có thứ tự quý như thế nào?) |
| 4 | Chọn xúc xắc để gieo lại (liệt kê đầy đủ) | Xác suất thắng khi giữ theo từng tình huống |
| 5 | Gieo thử để ước lượng (Monte Carlo) | Gieo 10, 100, 1.000 lần rồi so với đường đáp đúng |
| Đối đầu | Cảm · 30 lần · 300 lần · đếm mọi trường hợp | 200 ván giống nhau, tỉ lệ thắng kỳ vọng |

Kiểm tra (hạt giống cố định 1.500 ván, tỷ lệ thắng kỳ vọng): đoán 33,4% · 30 lần 33,2% · 300 lần 35,4% · đếm mọi trường hợp 35,7%. Số trường hợp của hạng bài tung đầu: 6·150·300·240·1.200·1.800·3.600·480 (sảnh < cù lũ, không đôi < một đôi).

## ④ Blackjack Đại hàng hải 2 — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Blackjack chỉ có rút và dừng (nhà cái dừng ở 17, bộ bài vô hạn) | — |
| 2 | Một ván với AbaBot làm nhà cái | Lời gợi ý của Haru (hai kỳ vọng) |
| 3 | Suy từ nhà cái | Phân bố kết quả cuối theo lá bài nhà cái |
| 4 | Bảng kỳ vọng (Bellman) | Bảng rút/dừng, mục AI phán đoán (16 thì luôn dừng?) |
| 5 | Chơi rồi lấy trung bình (Monte Carlo học, bắt đầu thăm dò) | Học 1 nghìn, 10 nghìn, 100 nghìn ván, so với bảng đáp đúng |
| Đối đầu | Bắt chước nhà cái · không bao giờ quá · bảng đã học | Cùng 20 nghìn ván bài, biểu đồ chip tích lũy |

Kiểm tra: khi nhà cái là 6 thì xác suất quá là 42,3% · trung bình mỗi ván bảng tốt nhất −2,42%, bắt chước nhà cái −5,67%, không quá −9,07% · học 100 nghìn ván, trùng đáp đúng 192/200 (trung bình 5 hạt giống).

## ⑤ Đua slime — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Đường đua slime của phòng (5 con, trạng thái, tỉ lệ cố định), bài toán máy đánh bạc nhiều khe | — |
| 2 | Cổ vũ trực tiếp | Màn đua, bảng ghi chép của Haru |
| 3 | Thăm dò và khai thác (ε-tham lam) | ε 0 · 0,1 · 0,3, mở phần thưởng thật, mục AI phán đoán (chỉ con đang nổi?) |
| 4 | Thưởng thêm (UCB) | Ba cách × 20 lần × 1.000 cuộc đua |
| 5 | Xem trạng thái rồi chọn (bandit ngữ cảnh) | Trung bình 15 trường hợp (slime × trạng thái) |
| Đối đầu | Chỉ Mallang · ε-tham lam · xem trạng thái | Cùng 1.000 cuộc đua, biểu đồ thu chi bánh quy |

Kiểm chứng (200 nghìn lượt đua): phần thưởng trung bình Malang 0,83 · Mongri 1,06 (duy nhất vượt 1) · với 1.000 lượt tìm được Mongri UCB 14/20, ε-tham lam 9/20, không khám phá 4/20 · cân bằng cookie xem trạng thái +202, chỉ Malang −157.

Không dùng tranh và nhân vật của game gốc (③④ KOEI 「Đại hàng hải 2」, ⑤ NC Soft 「Lineage」 slime và NPC): chỉ mô tả luật và khung (thay tiền bằng chip thực hành, bánh quy). Tranh là pixel art làm bằng Genspark (bìa, nền, sprite, cảnh kết quả, chuyển WebP bằng `build/import_art.py`), hướng dẫn tranh: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## Nội dung đã sửa
- v1.7 (2026-11-27): phản ánh pixel art ③·④·⑤ — thumbnail bìa và mục lục, bàn xúc xắc và hình xúc xắc, bàn bài blackjack, biểu cảm trợ lý AbaBot và mặt sau lá bài, đường đua slime (bố trí làn và vạch đích theo tranh), năm con slime (kèm hình nhảy), cảnh kết quả ba game (lớp phủ kết quả trong build/game.js). Chỉnh bố trí bàn trên màn hình điện thoại. Tranh quầy vé được giữ lại do vấn đề họa tiết lưới.
- v1.6 (2026-11-27): thêm ③ Xúc xắc Đại hàng hải 2 · ④ Blackjack Đại hàng hải 2 · ⑤ Đua slime (học tăng cường), mục lục 3 thẻ (mê cung là ⑥ đang chuẩn bị), hiệu ứng âm thanh (xúc xắc, lá bài, slime, xuất phát), build/game.js · game.css · kgcommon.py dùng chung, kiểm tra code/check_dice · blackjack · slime.js, 3 hướng dẫn tranh Genspark. Bìa tạm tự chuyển khi có tranh.
- v1.5 (2026-11-22): bản giải thích dễ (ai-lab-extend) — viết lại 6 hộp công thức của trợ lý trong ① và ② theo thứ tự 'nói bằng lời → xem bằng hình → thử bằng số → viết công thức (gấp)'. Số công thức hiện trực tiếp: ① 36→3 chỗ, ② 23→2 chỗ (không tính ghi kích thước bảng, code/formula_count.py). Đổi công thức tính trong bước 30 giây ôn tập và nặn bát thành lời. Số câu đố và số nút chỉ mục kiến thức không đổi.
- v1.4 (2026-11-21): thêm hiệu ứng âm thanh (build/sfx.js, tạo bằng Web Audio không cần file âm thanh) — ② tiếng đồng xu leng keng, tiếng suy nghĩ/hoảng của AbaBot, tiếng đồng xu trượt, tiếng thành công, kèn chiến thắng, tiếng thua thảm; ① tiếng đặt số, còi báo vi phạm luật, kèn hoàn thành, kết quả đua. Thêm nút bật/tắt âm thanh (được trình duyệt ghi nhớ).
- v1.3 (2026-11-21): ② Đã thêm pixel art trò chơi đồng xu — bìa, màn hình trò chơi Giữ lại 1 đồng xu (quán rượu bến cảng, AbaBot, khung hội thoại, chọn nhân vật Haru/Sia/Moa, cảnh kết quả), màn hình bàn Di chuyển đồng xu (đồng vàng và bạc trượt sang vị trí mới), ảnh thu nhỏ thẻ mục lục.
- v1.2 (2026-11-21): ① Đã cập nhật bìa pixel art Sudoku và hai cảnh (tạo bát, đua), thay ảnh thu nhỏ thẻ mục lục.
- v1.1 (2026-11-21): ② Đã thêm trò chơi đồng xu Đại hàng hải 4; mục lục ③ chuyển sang Mê cung (đang chuẩn bị); liên kết ② ở cuối phần ①. Đã tách kiểu khung giải thích chung sang build/page.css.
- v1.0 (2026-11-21): Mục lục loạt bài và công bố đầu tiên ① Sudoku.

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 用 AI 玩游戏系列

这是一个实验室讲解系列：实验室成员 Haru、Sia、Moa 作为玩家亲自试玩游戏，并跟着看 AI 如何玩同一个游戏。

- 系列目录：https://adminmrobo.github.io/ai_game_lab/index.zh.html
- 作者：安尚善（(株)M-Robo CEO） · [作者介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 篇 | 游戏 | 主题 | 页面 |
|---|---|---|---|
| ① | 数独 | AI 是怎样解数独的？— 能量模型（造碗、滚球） | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | 大航海时代 4 硬币游戏 | AI 怎样找到必胜法？— 从后往前推（博弈树）、自己下棋学习（Q 学习）、找出所有走法（广度优先搜索） | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | 大航海时代 2 骰子 | AI 怎样用概率做选择？— 数完所有情况（组合数）、掷着估计（蒙特卡洛） | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | 大航海时代 2 二十一点 | AI 怎样决定要不要拿牌？— 看庄家、期望值表（贝尔曼）、玩过后取平均（蒙特卡洛学习） | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | 史莱姆赛跑（改编自天堂史莱姆赛场） | 强化学习怎样学习未知的概率？— 探索与利用（ε-贪心）、给奖励（UCB）、看状态再选（上下文赌博机） | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | 迷宫 | 筹备中 | — |

## 语言

本系列有韩文原版和 6 种外文版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是支持的语言，会切换到对应语言版。若通过译文网址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 文件夹
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## 构建与校验
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① 数独 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 数独是怎样的游戏 | 4×4 练习板，9×9 简单·普通 |
| 2 | 数罚分 | 罚分放大镜 |
| 3 | 做成碗的形状 | 把 2～6 个空格的所有答案按罚分高度排成碗 |
| 4 | 为什么叫“能量” | 放球试试 |
| 5 | 造碗（学习） | 学习罚分表 |
| 6 | 滚球（推理） | 调节摇晃，AI 判断角 |
| 赛跑 | Haru 0 · Sia 0.45 · Moa 0.9 | 预测、赛跑、各跑 10 局看看 |

基础论文：Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

校验（固定种子 40 局）：Haru 40 局全部困在小洼地 · Sia 40/40 成功（平均 959 步） · Moa 0/40

## ② 大航海时代 4 硬币游戏 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 两种硬币游戏（留下 1 枚硬币·移动硬币） | — |
| 2 | 算盘宝与留下 1 枚硬币 | 设定起始数量、选择先手，Haru 的提示 |
| 3 | 从后往前推（博弈树） | 1～25 枚的胜负表，AI 判断角（先手一定有利？） |
| 4 | 自己下棋学习（Q 学习） | 1～1000 局的得分表，与算盘宝下 100 局 |
| 5 | 移动硬币 — 找出所有走法（广度优先搜索） | 亲手移动、各走法的布局、攻略文章校验 |
| 对决 | 用 Haru 10 局·Sia 100 局·Moa 1000 局培养的 AI 对战算盘宝 | 预测、对决 |

校验：输的位置 1, 5, 9, 13, 17, 21, 25 · 与算盘宝对战的平均胜利（10 个种子）10 局 16 / 100 局 90 / 300 局以上 100 · 移动硬币布局 10 种，最短 2 步 · 搜索摘要中的五步解法中第 2 步是废棋，第 4 步已经是银银金金金。

没有使用原作游戏的画面和人物图（只说明规则）。像素画提示词：`COVER_PROMPTS_ai_game_coin.md`

## ③ 大航海时代 2 骰子 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 五颗骰子扑克（三位玩家，可重掷一次），牌型表 | — |
| 2 | 酒馆桌上的三个人 | 与算盘宝和果蝇对战，Haru 的提示（精确获胜概率） |
| 3 | 数完所有情况 | 数出7,776种，AI判断角（牌型按珍贵顺序？） |
| 4 | 选择重掷的骰子（完全枚举） | 各局面保留时的获胜概率 |
| 5 | 掷着估计（蒙特卡洛） | 各掷10·100·1,000次与正确线比较 |
| 对决 | 感觉 · 30 次 · 300 次 · 数完所有情况 | 同样 200 局，期望胜率 |

验算（固定种子1,500局，期望胜率）：凭感觉33.4% · 30次33.2% · 300次35.4% · 全部计数35.7%。首掷牌型情况数 6·150·300·240·1,200·1,800·3,600·480（顺子 < 葫芦，无对子 < 一对）。

## ④ 大航海时代 2 二十一点 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 只有要牌与停牌的二十一点（庄家 17 停牌，无限牌组） | — |
| 2 | 与庄家算盘宝玩一局 | Haru 的提示（两种期望值） |
| 3 | 看庄家 | 各庄家明牌下的最终结果分布 |
| 4 | 期望值表（贝尔曼） | 要牌·停牌表，AI 判断角（16 点一定停牌？） |
| 5 | 玩过后取平均（蒙特卡洛学习，开始探索） | 学习 1 千、1 万、10 万局，与正确答案表比较 |
| 对决 | 模仿庄家 · 绝不爆牌 · 学会的表 | 同样 2 万局，累计筹码图 |

校验：庄家明牌 6 时爆牌概率 42.3% · 每局平均最好的表 −2.42%，模仿庄家 −5.67%，绝不爆牌 −9.07% · 10 万局学习的表与正确答案一致 192/200（5 个种子平均）。

## ⑤ 史莱姆赛跑 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 研究室史莱姆赛场（5 只、状态、固定赔率），多臂老虎机问题 | — |
| 2 | 亲自加油 | 比赛画面，Haru 的记录表 |
| 3 | 探索与利用（ε-贪心） | ε 0·0.1·0.3，打开真实份额，AI 判断角（只选人气最高的？） |
| 4 | 给奖励（UCB） | 三种方法 × 20次 × 1,000场比赛 |
| 5 | 看状态再选（上下文赌博机） | （史莱姆 × 状态）15 种的平均 |
| 对决 | 只选 Mallang · ε-贪心 · 看状态选择 | 同一1,000场比赛，饼干收支图 |

验算（20万场比赛）：返还份额 软糖 0.83 · 萌萌 1.06（唯一超过1）· 1,000次找到萌萌 UCB 14/20，ε-贪心 9/20，无探索 4/20 · 饼干收支 看状态 +202，软糖只押 −157。

没有使用原作游戏的画面和人物（③④ KOEI《大航海时代 2》，⑤ NC SOFT《天堂》的史莱姆和 NPC）（只说明规则与框架，用练习筹码与饼干代替金钱）。画面是用 Genspark 制作的像素画（封面·背景·精灵·结果场景，通过 `build/import_art.py` 转换为 WebP），画面提示词：`COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## 修改内容
- v1.7（2026-11-27）：③·④·⑤ 加入像素画——封面与目录缩略图，骰子桌与骰子图，二十一点牌桌·庄家算盘宝表情·牌背，史莱姆赛场（按画面调整赛道和终点线位置）·五只史莱姆（含跳跃画面），三篇结果场景（build/game.js 的结果遮罩）。整理手机屏幕的桌面布局。售票处画面因网格图案问题暂缓。
- v1.6（2026-11-27）：新增 ③ 大航海时代 2 骰子 · ④ 大航海时代 2 二十一点 · ⑤ 史莱姆赛跑（强化学习），目录卡片增至 3 张（迷宫为 ⑥ 筹备中），音效（骰子、卡牌、史莱姆、起跑），公共 build/game.js·game.css·kgcommon.py，校验 code/check_dice·blackjack·slime.js，Genspark 画面提示词 3 份。临时封面在画面完成后自动切换。
- v1.5（2026-11-22）：简易讲解版（ai-lab-extend）——①·② 助手公式框 6 个改为“用话说 → 用图看 → 用数字试一次 → 用公式写（可折叠）”的顺序。屏幕上直接显示的公式 ① 36→3 处，② 23→2 处（不含棋盘大小标记，code/formula_count.py）。把 30 秒复习和碗的步骤中的计算式改为文字描述。测验题数和知识索引节点数不变。
- v1.4（2026-11-21）：加入音效（build/sfx.js，无需音频文件，用 Web Audio 生成）——② 硬币叮当、算盘宝思考/慌张、硬币滑动、成功、胜利号角，以及悲壮的游戏结束音；① 放置数字音、违规蜂鸣、完成号角、赛跑结果音。加入音效开/关按钮（记在浏览器中）。
- v1.3 (2026-11-21):② 硬币游戏像素画已加入——封面、一枚硬币留存游戏画面（港口酒馆、算盘宝、对话窗口、玩家哈鲁/西娅/茉雅选择、结果场景）、硬币移动桌面画面（金币、银币滑动移动），以及目录卡片缩略图。
- v1.2 (2026-11-21):① 数独像素画封面及场景两张（做碗、蕾丝）已加入，目录卡片缩略图已更换。
- v1.1 (2026-11-21):② 大航海时代4硬币游戏已加入；目录③迷宫（准备中）已移动；①整理结尾添加了②的链接。公共解说框样式已分离至 build/page.css。
- v1.0 (2026-11-21):系列目录及①数独首次公开。

---

<a id="en"></a>

# AI Game Series

A lab commentary series where lab family members Haru, Sia, and Moa play the games themselves, and then follow how the AI plays the same games.

- Series table of contents: https://adminmrobo.github.io/ai_game_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Episode | Game | Topic | Page |
|---|---|---|---|
| ① | Sudoku | How does AI solve Sudoku? — energy models (building a bowl, rolling a ball) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | Age of Sail 4 coin game | How does AI find a winning strategy? — working backward (game tree), learning by self-play (Q-learning), finding all moves (breadth-first search) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | Age of Sail 2 Dice | How does AI choose with probability? — counting all cases (combinatorics), estimating by rolling (Monte Carlo) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | Age of Sail 2 Blackjack | How does AI decide whether to hit or stand? — working out the dealer, a value table (Bellman), trying and averaging (Monte Carlo learning) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | Slime Race (adapted from the Lineage slime racetrack) | How does reinforcement learning learn unknown probabilities? — exploring vs. using (ε-greedy), giving bonuses (UCB), choosing while seeing the state (contextual bandits) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | Maze | Coming soon | — |

## Language

This series is available in the Korean original and six translated versions.

- How to choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your chosen language is remembered by the browser.
- Automatic switching: on a first visit to the Korean page, if the browser language is supported it moves to that language version. Opening a translated address keeps it as is.
- Add `?lang=en` (for example) to the end of the address to open that language directly.
- Language files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Folder
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## Build and check
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① Sudoku — overview
| Step | Content | Try it yourself |
|---|---|---|
| 1 | What kind of game is Sudoku? | 4×4 practice board, 9×9 easy and normal |
| 2 | Counting penalties | Penalty magnifier |
| 3 | Building the bowl shape | Standing all answers of the 2–6 empty-cell board on the penalty height |
| 4 | Why "energy"? | Drop the ball |
| 5 | Building the bowl (learning) | Learning the penalty table |
| 6 | Rolling the ball (inference) | Shaking control, AI judgment corner |
| Race | Haru 0 · Sia 0.45 · Moa 0.9 | Predict, race, run 10 rounds each |

Source paper: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

Check run (40 rounds with fixed seed): Haru 40/40 stuck in a small dip · Sia 40/40 success (average 959 steps) · Moa 0/40

## ② Age of Sail 4 coin game — overview
| Step | Content | Try it yourself |
|---|---|---|
| 1 | Two coin games (leaving one coin, moving coins) | — |
| 2 | AbaBot and the 1-coin-left game | Choosing starting count and who goes first, Haru's tip |
| 3 | Working backward (game tree) | Win/lose table for 1–25 coins, AI judgment corner (does going first always win?) |
| 4 | Learning by playing itself (Q-learning) | Score table for 1–1000 rounds, 100 rounds vs. AbaBot |
| 5 | Moving coins — finding all moves (breadth-first search) | Moving directly, placement by move, strategy guide check |
| Showdown | AIs trained by Haru 10 rounds · Sia 100 rounds · Moa 1000 rounds vs. AbaBot | Predict, showdown |

Check: losing positions 1, 5, 9, 13, 17, 21, 25 · average wins vs. AbaBot (10 seeds) 10 rounds 16 / 100 rounds 90 / 300+ rounds 100 · 10 placements of moving coins, shortest 2 moves · the five-move solution in the search summary wastes a move at move 2 and is already gold-silver-gold-gold-gold by move 4.

The original game's art and character images were not used (only the rules are explained). Pixel-art prompt: `COVER_PROMPTS_ai_game_coin.md`

## ③ Daewohaehae 2 Dice — structure
| Step | Content | Try it yourself |
|---|---|---|
| 1 | Five-dice poker (three players, one re-roll), hand-ranking table | — |
| 2 | The three people at the table | Play against AbaBot and the Fruit Fly; Haru's tip (exact win probability) |
| 3 | Count all outcomes | Counting 7,776 outcomes, the AI judgment corner (is the hand ranking in order of rarity?) |
| 4 | Choosing which dice to re-roll (full enumeration) | Win probability for each keep choice in each situation |
| 5 | Estimate by rolling (Monte Carlo) | Rolling 10, 100, and 1,000 times each and comparing with the exact line |
| Showdown | Guess · 30 times · 300 times · count all outcomes | The same 200 games, expected win rate |

Check (fixed seed, 1,500 games, expected win rate): gut feeling 33.4% · 30 times 33.2% · 300 times 35.4% · counting every case 35.7%. First-roll hand category counts: 6·150·300·240·1,200·1,800·3,600·480 (straight < full house, no pair < one pair).

## ④ Daewohaehae 2 Blackjack — structure
| Step | Content | Try it yourself |
|---|---|---|
| 1 | Blackjack with only hit and stand (dealer stands on 17, infinite deck) | — |
| 2 | One hand against the dealer AbaBot | Haru's tip (two expected values) |
| 3 | Checking the dealer | Final-result distribution by dealer card |
| 4 | Expected-value table (Bellman) | Hit/stand table, AI verdict corner (always stand on 16?) |
| 5 | Play, then average (Monte Carlo learning, exploration starts) | Learn from 1,000, 10,000, and 100,000 games; compare with the answer table |
| Showdown | Imitating the dealer · never busting · the learned table | 20,000 hands of the same cards, cumulative-chip graph |

Check: busting chance when dealer shows 6 is 42.3% · best table average per hand −2.42%, dealer imitation −5.67%, never bust −9.07% · table learned from 100,000 games matches the answer in 192/200 (average over 5 seeds).

## ⑤ Slime Race — structure
| Step | Content | Try it yourself |
|---|---|---|
| 1 | Lab slime racetrack (5 slimes, status, fixed payouts), multi-armed bandit problem | — |
| 2 | Cheer yourself | Race screen, Haru's record sheet |
| 3 | Exploration and exploitation (ε-greedy) | ε 0 · 0.1 · 0.3, reveal true shares, AI verdict corner (only the popular slime?) |
| 4 | Bonus for uncertainty (UCB) | Three methods × 20 times × 1,000 runs |
| 5 | Choose by looking at the status (contextual bandit) | Average over 15 cases (slime × status) |
| Showdown | Only Malang · ε-greedy · status-aware | Cookie balance graph over the same 1,000 runs |

Check (200,000 runs): returned share Mallang 0.83 · Mongle 1.06 (the only one above 1) · found Mongle in 1,000 runs UCB 14/20, ε-greedy 9/20, no exploring 4/20 · cookie balance state-watching +202, Mallang only −157.

The original game's art and characters (③④ KOEI's 'Daewohaehae 2', ⑤ NCSOFT's 'Lineage' slimes and NPCs) were not used (only the rules and framework are explained, with practice chips and cookies instead of money). The art is pixel art made with Genspark (cover, backgrounds, sprites, result scenes, converted to WebP with `build/import_art.py`). Art prompts: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## Revision notes
- v1.7 (2026-11-27): ③④⑤ pixel art added — cover and contents thumbnails, dice table and dice art, blackjack card table, dealer AbaBot expressions, card backs, slime racetrack (lanes and finish line laid out to match the art), five slimes (including jumping frames), result scenes for the three games (result covers in build/game.js). Tidied the table layout for phone screens. The ticket-booth art is on hold due to a grid-pattern problem.
- v1.6 (2026-11-27): added ③ Daewohaehae 2 Dice · ④ Daewohaehae 2 Blackjack · ⑤ Slime Race (reinforcement learning), contents cards for 3 games (the maze is ⑥, in preparation), sound effects (dice, cards, slime, start), shared build/game.js · game.css · kgcommon.py, checks code/check_dice · blackjack · slime.js, three Genspark art prompts. Placeholder covers switch automatically when the art arrives.
- v1.5 (2026-11-22): plain-language edition (ai-lab-extend) — the six assistant formula boxes in ① and ② are rewritten in the order 'say it in words → see it as a picture → try the numbers → write the formula (collapsed)'. Formulas shown directly on screen: ① 36 → 3 places, ② 23 → 2 places (excluding the board-size notes, code/formula_count.py). The calculations in the 30-second review and bowl steps were turned into words. Quiz count and knowledge-index node count unchanged.
- v1.4 (2026-11-21): sound effects added (build/sfx.js, generated with Web Audio, no audio files) — ② coin clink, AbaBot thinking/panic, coin slide, success, victory fanfare, dramatic game over; ① number placement, rule-violation buzzer, completion fanfare, race results. Sound on/off button (remembered in the browser).
- v1.3 (2026-11-21): ② Added pixel art to the coin game — cover, the one-coin-left game screen (harbor tavern, AbaBot, dialogue box, choosing Haru/Sia/Moa as player, result scene), the coin-moving table screen (gold and silver coins sliding), and the index card thumbnail.
- v1.2 (2026-11-21): ① Added pixel-art Sudoku cover and two scenes (making a bowl, the race) and replaced the index card thumbnail.
- v1.1 (2026-11-21): ② Added the Age of Sail 4 coin game; moved ③ Maze (in preparation) in the index; added a ② link at the end of ①. Moved the shared commentary box style into build/page.css.
- v1.0 (2026-11-21): Series index and the first release of ① Sudoku.

---

<a id="zh"></a>

# 用 AI 玩游戏系列

这是一个实验室讲解系列：实验室成员 Haru、Sia、Moa 作为玩家亲自试玩游戏，并跟着看 AI 如何玩同一个游戏。

- 系列目录：https://adminmrobo.github.io/ai_game_lab/index.zh.html
- 作者：安尚善（(株)M-Robo CEO） · [作者介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 篇 | 游戏 | 主题 | 页面 |
|---|---|---|---|
| ① | 数独 | AI 是怎样解数独的？— 能量模型（造碗、滚球） | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | 大航海时代 4 硬币游戏 | AI 怎样找到必胜法？— 从后往前推（博弈树）、自己下棋学习（Q 学习）、找出所有走法（广度优先搜索） | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | 大航海时代 2 骰子 | AI 怎样用概率做选择？— 数完所有情况（组合数）、掷着估计（蒙特卡洛） | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | 大航海时代 2 二十一点 | AI 怎样决定要不要拿牌？— 看庄家、期望值表（贝尔曼）、玩过后取平均（蒙特卡洛学习） | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | 史莱姆赛跑（改编自天堂史莱姆赛场） | 强化学习怎样学习未知的概率？— 探索与利用（ε-贪心）、给奖励（UCB）、看状态再选（上下文赌博机） | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | 迷宫 | 筹备中 | — |

## 语言

本系列有韩文原版和 6 种外文版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是支持的语言，会切换到对应语言版。若通过译文网址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 文件夹
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## 构建与校验
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① 数独 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 数独是怎样的游戏 | 4×4 练习板，9×9 简单·普通 |
| 2 | 数罚分 | 罚分放大镜 |
| 3 | 做成碗的形状 | 把 2～6 个空格的所有答案按罚分高度排成碗 |
| 4 | 为什么叫“能量” | 放球试试 |
| 5 | 造碗（学习） | 学习罚分表 |
| 6 | 滚球（推理） | 调节摇晃，AI 判断角 |
| 赛跑 | Haru 0 · Sia 0.45 · Moa 0.9 | 预测、赛跑、各跑 10 局看看 |

基础论文：Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

校验（固定种子 40 局）：Haru 40 局全部困在小洼地 · Sia 40/40 成功（平均 959 步） · Moa 0/40

## ② 大航海时代 4 硬币游戏 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 两种硬币游戏（留下 1 枚硬币·移动硬币） | — |
| 2 | 算盘宝与留下 1 枚硬币 | 设定起始数量、选择先手，Haru 的提示 |
| 3 | 从后往前推（博弈树） | 1～25 枚的胜负表，AI 判断角（先手一定有利？） |
| 4 | 自己下棋学习（Q 学习） | 1～1000 局的得分表，与算盘宝下 100 局 |
| 5 | 移动硬币 — 找出所有走法（广度优先搜索） | 亲手移动、各走法的布局、攻略文章校验 |
| 对决 | 用 Haru 10 局·Sia 100 局·Moa 1000 局培养的 AI 对战算盘宝 | 预测、对决 |

校验：输的位置 1, 5, 9, 13, 17, 21, 25 · 与算盘宝对战的平均胜利（10 个种子）10 局 16 / 100 局 90 / 300 局以上 100 · 移动硬币布局 10 种，最短 2 步 · 搜索摘要中的五步解法中第 2 步是废棋，第 4 步已经是银银金金金。

没有使用原作游戏的画面和人物图（只说明规则）。像素画提示词：`COVER_PROMPTS_ai_game_coin.md`

## ③ 大航海时代 2 骰子 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 五颗骰子扑克（三位玩家，可重掷一次），牌型表 | — |
| 2 | 酒馆桌上的三个人 | 与算盘宝和果蝇对战，Haru 的提示（精确获胜概率） |
| 3 | 数完所有情况 | 数出7,776种，AI判断角（牌型按珍贵顺序？） |
| 4 | 选择重掷的骰子（完全枚举） | 各局面保留时的获胜概率 |
| 5 | 掷着估计（蒙特卡洛） | 各掷10·100·1,000次与正确线比较 |
| 对决 | 感觉 · 30 次 · 300 次 · 数完所有情况 | 同样 200 局，期望胜率 |

验算（固定种子1,500局，期望胜率）：凭感觉33.4% · 30次33.2% · 300次35.4% · 全部计数35.7%。首掷牌型情况数 6·150·300·240·1,200·1,800·3,600·480（顺子 < 葫芦，无对子 < 一对）。

## ④ 大航海时代 2 二十一点 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 只有要牌与停牌的二十一点（庄家 17 停牌，无限牌组） | — |
| 2 | 与庄家算盘宝玩一局 | Haru 的提示（两种期望值） |
| 3 | 看庄家 | 各庄家明牌下的最终结果分布 |
| 4 | 期望值表（贝尔曼） | 要牌·停牌表，AI 判断角（16 点一定停牌？） |
| 5 | 玩过后取平均（蒙特卡洛学习，开始探索） | 学习 1 千、1 万、10 万局，与正确答案表比较 |
| 对决 | 模仿庄家 · 绝不爆牌 · 学会的表 | 同样 2 万局，累计筹码图 |

校验：庄家明牌 6 时爆牌概率 42.3% · 每局平均最好的表 −2.42%，模仿庄家 −5.67%，绝不爆牌 −9.07% · 10 万局学习的表与正确答案一致 192/200（5 个种子平均）。

## ⑤ 史莱姆赛跑 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 研究室史莱姆赛场（5 只、状态、固定赔率），多臂老虎机问题 | — |
| 2 | 亲自加油 | 比赛画面，Haru 的记录表 |
| 3 | 探索与利用（ε-贪心） | ε 0·0.1·0.3，打开真实份额，AI 判断角（只选人气最高的？） |
| 4 | 给奖励（UCB） | 三种方法 × 20次 × 1,000场比赛 |
| 5 | 看状态再选（上下文赌博机） | （史莱姆 × 状态）15 种的平均 |
| 对决 | 只选 Mallang · ε-贪心 · 看状态选择 | 同一1,000场比赛，饼干收支图 |

验算（20万场比赛）：返还份额 软糖 0.83 · 萌萌 1.06（唯一超过1）· 1,000次找到萌萌 UCB 14/20，ε-贪心 9/20，无探索 4/20 · 饼干收支 看状态 +202，软糖只押 −157。

没有使用原作游戏的画面和人物（③④ KOEI《大航海时代 2》，⑤ NC SOFT《天堂》的史莱姆和 NPC）（只说明规则与框架，用练习筹码与饼干代替金钱）。画面是用 Genspark 制作的像素画（封面·背景·精灵·结果场景，通过 `build/import_art.py` 转换为 WebP），画面提示词：`COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## 修改内容
- v1.7（2026-11-27）：③·④·⑤ 加入像素画——封面与目录缩略图，骰子桌与骰子图，二十一点牌桌·庄家算盘宝表情·牌背，史莱姆赛场（按画面调整赛道和终点线位置）·五只史莱姆（含跳跃画面），三篇结果场景（build/game.js 的结果遮罩）。整理手机屏幕的桌面布局。售票处画面因网格图案问题暂缓。
- v1.6（2026-11-27）：新增 ③ 大航海时代 2 骰子 · ④ 大航海时代 2 二十一点 · ⑤ 史莱姆赛跑（强化学习），目录卡片增至 3 张（迷宫为 ⑥ 筹备中），音效（骰子、卡牌、史莱姆、起跑），公共 build/game.js·game.css·kgcommon.py，校验 code/check_dice·blackjack·slime.js，Genspark 画面提示词 3 份。临时封面在画面完成后自动切换。
- v1.5（2026-11-22）：简易讲解版（ai-lab-extend）——①·② 助手公式框 6 个改为“用话说 → 用图看 → 用数字试一次 → 用公式写（可折叠）”的顺序。屏幕上直接显示的公式 ① 36→3 处，② 23→2 处（不含棋盘大小标记，code/formula_count.py）。把 30 秒复习和碗的步骤中的计算式改为文字描述。测验题数和知识索引节点数不变。
- v1.4（2026-11-21）：加入音效（build/sfx.js，无需音频文件，用 Web Audio 生成）——② 硬币叮当、算盘宝思考/慌张、硬币滑动、成功、胜利号角，以及悲壮的游戏结束音；① 放置数字音、违规蜂鸣、完成号角、赛跑结果音。加入音效开/关按钮（记在浏览器中）。
- v1.3 (2026-11-21):② 硬币游戏像素画已加入——封面、一枚硬币留存游戏画面（港口酒馆、算盘宝、对话窗口、玩家哈鲁/西娅/茉雅选择、结果场景）、硬币移动桌面画面（金币、银币滑动移动），以及目录卡片缩略图。
- v1.2 (2026-11-21):① 数独像素画封面及场景两张（做碗、蕾丝）已加入，目录卡片缩略图已更换。
- v1.1 (2026-11-21):② 大航海时代4硬币游戏已加入；目录③迷宫（准备中）已移动；①整理结尾添加了②的链接。公共解说框样式已分离至 build/page.css。
- v1.0 (2026-11-21):系列目录及①数独首次公开。

---

<a id="ja"></a>

# AIで解くゲームシリーズ

研究室の仲間ハル・シア・モアがプレイヤーになってゲームを実際に解き、AIが同じゲームをどう解くかを追いかける研究室解説シリーズです。

- シリーズ目次: https://adminmrobo.github.io/ai_game_lab/index.ja.html
- 執筆: アン・サンソン (株式会社M-Robo 代表) · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 編 | ゲーム | 主題 | ページ |
|---|---|---|---|
| ① | スドク | AIはスドクをどう解くのか？ — エネルギーモデル(器づくり・ボール転がし) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | 大航海時代4 コインゲーム | AIは必勝法をどう見つけるのか？ — 後ろから考える(ゲーム木)・自分で打ちながら学ぶ(Q学習)・すべての手を探す(幅優先探索) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | 大航海時代2 ダイス | AIは確率でどう選ぶのか？ — すべての場合を数える(場合の数)・転がして見当をつける(モンテカルロ) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | 大航海時代2 ブラックジャック | AIはカードを引くか止めるかをどう決めるのか？ — ディーラーを見抜く・期待値表(ベルマン)・やってみて平均を取る(モンテカルロ学習) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | スライムレース(リネージュのスライム競争場をアレンジ) | 強化学習は知らない確率をどう学ぶのか？ — 探索と活用(ε-greedy)・おまけをあげる(UCB)・状態を見て選ぶ(文脈バンディット) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | 迷路 | 準備中 | — |

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合にその言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## フォルダ
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## ビルドと検算
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① スドク — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | スドクはどんなゲームか | 4×4の練習盤、9×9の易しい・普通 |
| 2 | ペナルティを数える | ペナルティの虫眼鏡 |
| 3 | 器の形にする | 空きマス2〜6個の盤のすべての答えを、ペナルティの高さで立てる |
| 4 | なぜ「エネルギー」なのか | ボールを置いてみる |
| 5 | 器づくり(学習) | ペナルティ表を学ぶ |
| 6 | ボール転がし(推論) | 揺らしの調整、AI判断コーナー |
| レース | ハル 0 · シア 0.45 · モア 0.9 | 予測、レース、10回ずつ回してみる |

元の論文: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

検算(種を固定した40回): ハル 40回すべて小さな窪みに閉じ込め · シア 40/40成功(平均959歩) · モア 0/40

## ② 大航海時代4 コインゲーム — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | コインゲーム2種類(コインを1枚残す・コインを動かす) | — |
| 2 | 主判ボットとコインを1枚残す | 開始枚数・先攻の選び方、ハルのヒント |
| 3 | 後ろから考える(ゲーム木) | 1〜25枚の勝敗表、AI判断コーナー(先攻は必ず有利?) |
| 4 | 自分で打ちながら学ぶ(Q学習) | 点数表1〜1000回、主判ボットと100回 |
| 5 | コインを動かす — すべての手を探す(幅優先探索) | 自分で動かす、手ごとの配置、攻略記事の検算 |
| 対決 | ハル10回 · シア100回 · モア1000回で育てたAI 対 主判ボット | 予測、対決 |

検算: 負ける位置 1, 5, 9, 13, 17, 21, 25 · 主判ボット相手の平均勝利(種10個) 10回16 / 100回90 / 300回以上100 · コインを動かす配置10通り、最短2手 · 検索要約の5手の解説は2手目が無駄手、4手目で既に銀銀金金金。

原作ゲームの絵・人物絵は使っていません(ルールのみ説明)。ピクセルアートの指示文: `COVER_PROMPTS_ai_game_coin.md`

## ③ 大航海時代2 ダイス — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | サイコロ5個のポーカー(3人、1回振り直し)、役の表 | — |
| 2 | 酒場のテーブルの3人 | 主判ボット・ショウジョウバエ研究員と対戦、ハルのヒント(正確な勝率) |
| 3 | すべての場合を数える | 7,776通りを数える、AI判断コーナー(役は貴重な順?) |
| 4 | 振り直すサイコロを選ぶ(完全列挙) | 場面ごとに残すたびの勝率 |
| 5 | 転がして見当をつける(モンテカルロ) | 10・100・1,000回ずつ転がし、正解の線と比べる |
| 対決 | 勘 · 30回 · 300回 · すべての場合を数える | 同じ200戦、期待勝率 |

検算(種を固定した1,500戦、期待勝率): 勘 33.4% · 30回 33.2% · 300回 35.4% · すべての場合を数える 35.7%。最初の振りの役の場合の数 6・150・300・240・1,200・1,800・3,600・480(ストレート < フルハウス、ノーペア < ワンペア)。

## ④ 大航海時代2 ブラックジャック — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | 引く・止めるだけのブラックジャック(ディーラーは17で止まる、無限デッキ) | — |
| 2 | ディーラーの主判ボットと1ゲーム | ハルのヒント(二つの期待値) |
| 3 | ディーラーを見抜く | ディーラーのカードごとの最終結果の分布 |
| 4 | 期待値表(ベルマン) | 引く・止める表、AI判断コーナー(16なら必ず止める?) |
| 5 | やってみて平均を取る(モンテカルロ学習、探索スタート) | 1千・1万・10万ゲームの学習、正解の表と比べる |
| 対決 | ディーラーのまね · 絶対にバーストしない · 覚えた表 | 同じカード2万ゲーム、累積チップのグラフ |

検算: ディーラー6のときバーストする確率 42.3% · 1ゲームあたりの平均が最も良い表 −2.42%、ディーラーのまね −5.67%、バーストしない −9.07% · 10万ゲーム学習の表の正解一致 192/200(種5個の平均)。

## ⑤ スライムレース — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | 研究室のスライム競争場(5匹、状態、固定オッズ)、多腕スロットマシンの問題 | — |
| 2 | 自分で応援する | レースの画面、ハルの記録表 |
| 3 | 探索と活用(ε-greedy) | ε 0・0.1・0.3、本当の取り分を開いてみる、AI判断コーナー(人気のスライムだけ?) |
| 4 | おまけをあげる(UCB) | 3つの方法 × 20回 × 1,000回のレース |
| 5 | 状態を見て選ぶ(文脈バンディット) | (スライム × 状態)15通りの平均 |
| 対決 | モンモンだけ · ε-greedy · 状態を見て | 同じ1,000回のレース、クッキーの収支グラフ |

検算(20万回のレース): 返ってくる取り分 モンモン 0.83 · モンゴ 1.06(唯一1を超える) · 1,000回でモンゴを見つけた率 UCB 14/20、ε-greedy 9/20、探索なし 4/20 · クッキーの収支 状態を見る +202、モンモンだけ −157。

原作ゲームの絵・人物(③④ KOEI『大航海時代2』、⑤ NCSOFT『リネージュ』のスライムとNPC)は使っていません(ルールや枠組みのみ説明、お金の代わりに練習チップ・クッキー)。絵はGensparkで作ったピクセルアート(表紙・背景・スプライト・結果の場面、`build/import_art.py`でWebP変換)、絵の指示文: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## 修正内容
- v1.7 (2026-11-27): ③・④・⑤ のピクセルアートを反映 — 表紙・目次サムネイル、ダイスのテーブルとサイコロの絵、ブラックジャックのカードのテーブル・ディーラー主判ボットの表情・カードの裏面、スライム競争場(絵に合わせてレーン・ゴールラインを配置)・スライム5匹(跳ねる絵を含む)、3編の結果の場面(build/game.jsの結果の覆い)。スマホ画面のテーブル配置を整理。窓口の絵は格子模様の問題で保留。
- v1.6 (2026-11-27): ③ 大航海時代2 ダイス · ④ 大航海時代2 ブラックジャック · ⑤ スライムレース(強化学習) を追加、目次カード3枚(迷路は⑥ 準備中)、効果音(サイコロ・カード・スライム・スタート)、共通の build/game.js · game.css · kgcommon.py、検算 code/check_dice・blackjack・slime.js、Gensparkの絵の指示文3種。仮の表紙は絵が来たら自動で切り替わる。
- v1.5 (2026-11-22): やさしい説明版(ai-lab-extend) — ①・② 助手の数式箱6つを「言葉で言うと → 図で見る → 数字で一度 → 式で書くと(折りたたみ)」の順に書き直し。画面にすぐ見える数式表示 ① 36→3か所、② 23→2か所(盤の大きさの表記を除く、code/formula_count.py)。30秒復習・器の段階の計算式を言葉に変えた。クイズ数・知識索引のノード数はそのまま。
- v1.4 (2026-11-21): 効果音を追加(build/sfx.js、音源ファイルなしでWeb Audioにより生成) — ② コインのチャリン・主判ボットの考え中/動揺・コインのすべり・成功・勝利のファンファーレ・無残なゲームオーバー、① 数字を置く音・ルール違反のブザー・完成のファンファーレ・レースの結果。効果音のオン/オフボタン(ブラウザに記憶)。
- v1.3 (2026-11-21): ② コインゲームのピクセルアート反映 — 表紙、1枚残しゲームの画面（港の酒場・アバボット・会話ウィンドウ・プレイヤーのハル／シア／モア選択・結果場面）、コイン移動テーブルの画面（金貨・銀貨がすべって移動）、目次カードのサムネイル。
- v1.2 (2026-11-21): ① 数独のピクセルアート表紙・場面2枚（器づくり、レース）を反映、目次カードのサムネイルを差し替え。
- v1.1 (2026-11-21): ② 大航海時代4のコインゲームを追加、目次 ③ 迷路（準備中）へ移動、① 整理の最後に ② へのリンク。共通の解説ボックスのスタイルを build/page.css に分離。
- v1.0 (2026-11-21): シリーズの目次と ① 数独の初公開。

---

<a id="uz"></a>

# AI bilan oʻynab oʻrganing seriyasi

Laboratoriya a’zolari Haru, Sia va Moa o‘yinchi sifatida o‘yinni o‘zlari yechadi, sun’iy intellekt xuddi shu o‘yinni qanday yechishini kuzatadi — laboratoriya sharhi seriyasi.

- Seriya mundarijasi: https://adminmrobo.github.io/ai_game_lab/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Qism | O‘yin | Mavzu | Sahifa |
|---|---|---|---|
| ① | Sudoku | Sun’iy intellekt sudokuni qanday yechadi? — Energiya modeli (idish yasash · to‘p dumalatish) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | Dengiz asri 4 tanga o‘yini | Sun’iy intellekt g‘alaba yo‘lini qanday topadi? — Orqadan hisoblash (o‘yin daraxti) · o‘zini o‘zi o‘ynab o‘rganish (Q-o‘rganish) · barcha yurishlarni topish (kenglik bo‘yicha qidirish) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | Dengiz asri 2 zar o‘yini | Sun’iy intellekt ehtimollikni qanday tanlaydi? — barcha holatlarni sanash (kombinatorika) · tashlab baholash (Monte-Karlo) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | Dengiz asri 2 blekjek | Sun’iy intellekt olish yoki to‘xtashni qanday hal qiladi? — dilerni hisoblash · qiymatlar jadvali (Bellman) · o‘ynab o‘rtacha olish (Monte-Karlo o‘rganish) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | Shilimshiq poygasi (Lineage shilimshiq poyga maydonidan moslashtirilgan) | Mustahkamlovchi o‘rganish noma’lum ehtimollikni qanday o‘rganadi? — izlash va foydalanish (ε-ochko‘z) · bonus berish (UCB) · holatga qarab tanlash (kontekstli bandit) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | Labirint | Tayyorlanmoqda | — |

## Til

Bu seriya asl koreys nusxasi va 6 ta tilda ko‘rinishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxati yoki pastki o‘ng burchakdagi 🌐 belgidan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreys sahifasiga birinchi marta kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi nusxaga o‘tiladi. Tarjima manzili orqali kirsangiz, o‘sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, shu tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Papka
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## Yig‘ish va tekshirish
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① Sudoku — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Sudoku qanday o‘yin | 4×4 mashq taxtasi, 9×9 oson va o‘rta |
| 2 | Jarimalarni sanash | Jarima ko‘zoynagi |
| 3 | Idish shaklida yasash | 2–6 bo‘sh joyli taxtaning barcha javoblarini jarima balandligida qurish |
| 4 | Nega "energiya" | To‘p qo‘yib ko‘ring |
| 5 | Idish yasash (o‘rganish) | Jarimalar jadvalini o‘rganish |
| 6 | To‘p dumalatish (xulosa) | Silkitishni sozlash, AI qaror burchagi |
| Poyga | Haru 0 · Sia 0,45 · Moa 0,9 | Bashorat, poyga, 10 martadan aylantirib ko‘rish |

Asosiy maqola: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

Tekshiruv (urug‘ qotirilgan 40 o‘yin): Haru 40 tasi kichik chuqurchada qoldi · Sia 40/40 muvaffaqiyat (o‘rtacha 959 qadam) · Moa 0/40

## ② Dengiz asri 4 tanga o‘yini — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Tanga o‘yinining ikki turi (1 tanga qoldirish · tanga ko‘chirish) | — |
| 2 | Ajdarbot va 1 tangani qoldirish | Boshlang‘ich sonini va birinchi yurishni tanlash, Haruning maslahati |
| 3 | Orqadan hisoblash (o‘yin daraxti) | 1–25 tanga g‘alaba/mag‘lubiyat jadvali, AI qaror burchagi (birinchi yurish doim foydalimi?) |
| 4 | O‘zini o‘ynab o‘rganish (Q-o‘rganish) | 1–1000 o‘yin ball jadvali, Ababot bilan 100 o‘yin |
| 5 | Tanga ko‘chirish — barcha yurishlarni topish (kenglik bo‘yicha qidirish) | Qo‘lda ko‘chirish, har yurishning joylashuvi, maqola tekshiruvi |
| Duel | Haru 10 o‘yin · Sia 100 o‘yin · Moa 1000 o‘yin bilan o‘rgatilgan AI va Ababot | Bashorat, duel |

Tekshiruv: yutqazadigan joylar 1, 5, 9, 13, 17, 21, 25 · Ababotga qarshi o‘rtacha g‘alaba (10 urug‘) 10 o‘yin 16 / 100 o‘yin 90 / 300 va undan ko‘p 100 · tanga ko‘chirish 10 xil joylashuv, eng qisqa 2 yurish · qidiruv xulosasidagi besh yurish yechimi 2-yurishda behuda, 4-yurishda oltin-oltin-oltin-kumush-kumush allaqachon.

Asl o‘yin rasmlari va qahramon rasmlari ishlatilmagan (faqat qoidalar tushuntirilgan). Piksel-art ko‘rsatma: `COVER_PROMPTS_ai_game_coin.md`

## ③ Dengiz asri 2 zar o‘yini — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Besh zarli poker (uch kishi, bir marta qayta tashlash), hadlar jadvali | — |
| 2 | Port stolidagi uch kishi | Ababot va chivinlar bilan o‘yin, Haruning maslahati (aniq g‘alaba ehtimoli) |
| 3 | Barcha holatlarni sanash | 7 776 ta holatni sanash, AI hukm burchagi (kombinatsiyalar qadri?) |
| 4 | Qayta tashlanadigan zarlarni tanlash (to‘liq sanash) | Har bir qoldirish holatining g‘alaba ehtimoli |
| 5 | Tashlab baholash (Monte-Karlo) | 10·100·1 000 marta tashlab, toʻgʻri chiziq bilan solishtirish |
| Duel | His · 30 marta · 300 marta · barcha holatlarni sanash | Bir xil 200 o‘yin, kutilgan g‘alaba foizi |

Tekshiruv (urugʻ belgilangan 1 500 oʻyin, kutilgan gʻalaba ulushi): sezgi 33,4% · 30 marta 33,2% · 300 marta 35,4% · hamma holatni sanash 35,7%. Birinchi tashlash kombinatsiyalari soni 6·150·300·240·1 200·1 800·3 600·480 (strit < fulhaus, yuqori juftlik < juftlik).

## ④ Dengiz asri 2 blekjek — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Faqat olish va to‘xtash bilan blekjek (diler 17da to‘xtaydi, cheksiz deck) | — |
| 2 | Diler AbaBot bilan bir oʻyin | Haruning maslahati (ikki kutilgan qiymat) |
| 3 | Dilerni hisoblash | Diler kartasiga qarab yakuniy natijalar taqsimoti |
| 4 | Qiymatlar jadvali (Bellman) | Olish/to‘xtash jadvali, AI qaror burchagi (16 bo‘lsa doim to‘xtashmi?) |
| 5 | O‘ynab o‘rtacha olish (Monte-Karlo o‘rganish, izlashni boshlash) | 1ming · 10ming · 100ming o‘yin o‘rganish, to‘g‘ri jadval bilan solishtirish |
| Duel | Dilerga taqlid · hech qachon ortiqcha ketmaslik · o‘rgangan jadval | Bir xil 20 000 o‘yin, yig‘ilgan chip grafigi |

Tekshiruv: diler 6 bo‘lganda ortiqcha ketish ehtimoli 42,3% · bir o‘yin o‘rtacha eng yaxshi jadval −2,42%, diler taqlidi −5,67%, ortiqcha ketmaslik −9,07% · 100 ming o‘yin o‘rgangan jadval to‘g‘ri javobi 192/200 (5 urug‘ o‘rtachasi).

## ⑤ Shilimshiq poygasi — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Laboratoriya shilimshiq poyga maydoni (5 shilimshiq, holat, belgilangan koeffitsiyent), ko‘p yo‘lli slot masalasi | — |
| 2 | Oʻzingiz qoʻllab-quvvatlang | Poyga ekrani, Haruning yozuv jadvali |
| 3 | Izlash va foydalanish (ε-ochko‘z) | ε 0 · 0,1 · 0,3, haqiqiy ulushni ochish, AI qaror burchagi (faqat mashhur shilimshiqmi?) |
| 4 | Bonus berish (UCB) | Uch usul × 20 marta × 1 000 poyga |
| 5 | Holatga qarab tanlash (kontekstli bandit) | (shilimshiq × holat) 15 xil o‘rtacha |
| Duel | Faqat Yumshoq · ε-ochko‘z · holatga qarab | Bir xil 1 000 poyga, kuki balansi grafigi |

Tekshiruv (200 000 poyga): qaytariladigan ulush Yumshoq 0,83 · Moʻngʻiloy 1,06 (yagona 1 dan katta) · 1 000 poyada Moʻngʻiloyni topish UCB 14/20, ε-ochgʻgʻ 9/20, tajribasiz 4/20 · kuki balansi holatni koʻrish +202, faqat Yumshoq −157.

Asl o‘yin rasmlari va qahramonlari (③④ KOEI «Dengiz asri 2», ⑤ NCsoft «Lineage» shilimshiqlari va NPClari) ishlatilmagan (faqat qoidalar va shakl tushuntirilgan, pul o‘rniga o‘quv chiplari va kukilar). Rasmlar Genspark bilan yaratilgan piksel-art (muqova, fon, sprite, natija sahnalari, `build/import_art.py` bilan WebP), rasm ko‘rsatmalari: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## Tuzatilgan joylar
- v1.7 (2026-11-27): ③·④·⑤ piksel-art joriy etildi — muqova va mundarija miniatyuralari, zar stoli va zar rasmlari, blekjek kartalar stoli, diler Ababot ifodasi va karta orqasi, shilimshiq poyga maydoni (rasmga mos yo‘laklar va finish chizig‘i), besh shilimshiq (sakrash rasmi bilan), uchala o‘yin natija sahnalari (build/game.js dagi natija qopqog‘i). Telefon ekranida stol joylashuvi tartibga keltirildi. Kassa rasmi to‘r naqshli muammo tufayli kechiktirildi.
- v1.6 (2026-11-27): ③ Dengiz asri 2 zar o‘yini · ④ Dengiz asri 2 blekjek · ⑤ Shilimshiq poygasi (kuchaytirilgan o‘rganish) qo‘shildi, mundarijada 3 karta (labirint ⑥ tayyorlanmoqda), ovoz effektlari (zar, karta, shilimshiq, start), umumiy build/game.js · game.css · kgcommon.py, tekshiruv code/check_dice · blackjack · slime.js, Genspark rasm ko‘rsatmalari 3 ta. Vaqtinchalik muqova rasm tayyor bo‘lganda avtomatik almashadi.
- v1.5 (2026-11-22): oson tushuntirish varianti (ai-lab-extend) — ①·② da yordamchi formula qutilari 6 ta qayta yozildi: 'so‘z bilan → rasmda ko‘rish → raqam bilan bir marta → formula bilan yozish (yig‘iladi)' tartibida. Ekranda ko‘rinadigan formulalar ①: 36→3 joy, ②: 23→2 joy (taxta o‘lchami yozuvi bundan mustasno, code/formula_count.py). 30 soniyalik takrorlash va idish bosqichidagi hisoblash formulalari so‘z bilan almashtirildi. Savollar soni va bilim indeksi tugunlari o‘zgarmadi.
- v1.4 (2026-11-21): ovoz effektlari qo‘shildi (build/sfx.js, audio fayl yo‘q, Web Audio bilan yaratilgan) — ② tanga jiringlashi, Ababot fikrlashi/xavotiri, tanga sirpanishi, muvaffaqiyat, g‘alaba fanfari, achchiq mag‘lubiyat; ① raqam qo‘yish, qoida buzilishi signali, to‘liq yechim fanfari, poyga natijasi. Ovozni yoqish/o‘chirish tugmasi (brauzerda eslab qolinadi).
- v1.3 (2026-11-21): ② Qirqqa o'yin piksel-san'ati qo'shildi — muqova, bitta tanga qoldirish o'yini ekrani (portdagi meyxona, AbaBot, muloqot oynasi, o'yinchi tanlash — Haru/Sia/Moa — va natija sahnasi), tangalarni ko'chirish stoli ekrani (oltin va kumush tangalar siljiydi), mundarija kartasi miniatyurasi.
- v1.2 (2026-11-21): ① Sudoku piksel-san'atli muqova va 2 ta sahna (idish yasash, poyga) qo'shildi; mundarija kartasi miniatyurasi almashtirildi.
- v1.1 (2026-11-21): ② Buyuk dengiz sayohati 4 tanga o'yini qo'shildi; mundarija ③ labirintga (tayyorlanmoqda) ko'chirildi; ① oxiriga ② ga havola qo'shildi. Umumiy izoh qutisi uslubi build/page.css ga ajratildi.
- v1.0 (2026-11-21): Seriya mundarijasi va ① Sudoku birinchi marta ochildi.

---

<a id="ru"></a>

# Серия «Игры с ИИ»

В этой серии научная лаборатория: Ха-ру, Сия и Моа играют в игры сами, а затем показываются, как ИИ играет в ту же игру.

- Оглавление серии: https://adminmrobo.github.io/ai_game_lab/index.ru.html
- Автор: Ан Сансун (генеральный директор M-Robo) · [о авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Выпуск | Игра | Тема | Страница |
|---|---|---|---|
| ① | Судоку | Как ИИ решает судоку? — модель энергии (лепка чаши · катание шарика) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | Монетная игра из «Пиратов Великой эпохи 4» | Как ИИ находит выигрышную стратегию? — рассуждение с конца (дерево игры) · обучение через самоигру (Q-обучение) · перебор всех ходов (поиск в ширину) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | Кости из «Пиратов Великой эпохи 2» | Как ИИ выбирает по вероятности? — подсчёт всех случаев · прикидка броском (Монте-Карло) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | Блэкджек из «Пиратов Великой эпохи 2» | Как ИИ решает, брать карту или нет? — анализ дилера · таблица ожидаемых значений (Беллман) · обучение на опыте (Монте-Карло) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | Гонка слаймов (адаптация трассы слаймов из «Lineage») | Как обучение с подкреплением учится неизвестным вероятностям? — исследование и использование (ε-жадность) · бонус за неизвестное (UCB) · выбор по состоянию (контекстный бандит) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | Лабиринт | В разработке | — |

## Язык

Эта серия доступна на корейском оригинале и на шести иностранных языках.

- Как выбрать: в меню наверху выберите язык в 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Адрес переводной версии открывается без перехода.
- Добавьте `?lang=en`, как в примере, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Папка
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## Сборка и проверка
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① Судоку — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Что такое судоку | Тренировочная доска 4×4, 9×9 лёгкая и обычная |
| 2 | Подсчёт штрафов | Лупа штрафов |
| 3 | Лепка чаши | Все ответы для досок с 2–6 пустыми ячейками — как высоты чаши |
| 4 | Почему «энергия» | Пусти шарик |
| 5 | Лепка чаши (обучение) | Учим таблицу штрафов |
| 6 | Катание шарика (вывод) | Настройка встряски, блок «ИИ решает» |
| Гонка | Ха-ру 0 · Сия 0.45 · Моа 0.9 | Прогноз, гонка, 10 раундов |

Основная статья: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

Проверка (фиксированный seed, 40 раундов): Ха-ру 40 из 40 застряли в маленькой яме · Сия 40/40 успех (в среднем 959 шагов) · Моа 0/40

## ② Монетная игра из «Пиратов Великой эпохи 4» — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Две монетные игры (оставить 1 монету · передвинуть монеты) | — |
| 2 | Джуфбот и монетная игра «оставь одну» | Выбор количества монет и первого хода, совет Ха-ру |
| 3 | Рассуждение с конца (дерево игры) | Таблица побед/поражений для 1–25 монет, блок «ИИ решает» (первый ход всегда выгоден?) |
| 4 | Обучение через самоигру (Q-обучение) | Таблица очков за 1–1000 партий, Джуфбот и 100 партий |
| 5 | Передвинуть монеты — перебор всех ходов (поиск в ширину) | Ручной ход, расстановка по ходам, проверка по статье |
| Поединок | ИИ, обученный Ха-ру (10 партий), Сией (100) и Моа (1000), против Джуфбота | Прогноз, поединок |

Проверка: проигрышные позиции 1, 5, 9, 13, 17, 21, 25 · средняя победа против Джуфбота (10 семян) 10 партий 16 / 100 партий 90 / 300 и более 100 · расстановка «передвинуть монеты», 10 вариантов, минимум 2 хода · в пятиходовом решении из поиска второй ход — пустой, и на четвёртом уже «ёёё».

Оригинальные игровые картинки и изображения персонажей не использовались (только описание правил). Промпт для пиксель-арта: `COVER_PROMPTS_ai_game_coin.md`

## ③ Кости из «Пиратов Великой эпохи 2» — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Покер с пятью костями (три игрока, одна переброска), таблица комбинаций | — |
| 2 | Три игрока за столом | Игра с Джуфботом и Ко-Ко, совет Ха-ру (точная вероятность) |
| 3 | Подсчёт всех случаев | Перебор 7 776 исходов, блок ИИ-решения (старшинство комбинаций?) |
| 4 | Выбор, какие кости перебросить (полный перебор) | Вероятность победы при каждом варианте оставить кости |
| 5 | Прикидка броском (Монте-Карло) | Бросаем по 10, 100, 1 000 раз и сравниваем с правильным ответом |
| Поединок | Чутьё · 30 раз · 300 раз · подсчёт всех случаев | 200 одинаковых партий, ожидаемый процент побед |

Проверка (фиксированное зерно, 1 500 партий, ожидаемый шанс): интуиция 33.4% · 30 раз 33.2% · 300 раз 35.4% · перебор всех 35.7%. Число исходов первого броска по комбинациям: 6·150·300·240·1 200·1 800·3 600·480 (стрит < фулл-хаус, старшая карта < одна пара).

## ④ Блэкджек из «Пиратов Великой эпохи 2» — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Блэкджек только с «взять» и «стоп» (дилер берёт до 17, колода бесконечная) | — |
| 2 | Партия с дилером Джуфботом | Совет Ха-ру (два ожидаемых значения) |
| 3 | Анализ дилера | Распределение итогов по карте дилера |
| 4 | Таблица ожидаемых значений (Беллман) | Таблица «взять/стоп», блок «ИИ решает» (при 16 всегда стоп?) |
| 5 | Обучение на опыте (Монте-Карло, начало исследования) | Обучение на 1 тыс., 10 тыс. и 100 тыс. раздачах, сравнение с эталонной таблицей |
| Поединок | Имитация дилера · никогда не перебор · выученная таблица | 20 000 одинаковых раздач, график накопленных фишек |

Проверка: при карте дилера 6 перебор 42.3% · средний лучший итог −2.42% за раздачу, имитация дилера −5.67%, без перебора −9.07% · таблица после 100 тыс. раздач совпадает с эталоном в 192/200 (среднее по 5 семенам).

## ⑤ Гонка слаймов — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Лаборатория слаймов (5 слаймов, состояния, фиксированные выплаты), задача с многоруким бандитом | — |
| 2 | Ставить самому | Экран гонки, журнал Ха-ру |
| 3 | Исследование и использование (ε-жадность) | ε 0 · 0.1 · 0.3, раскрытие настоящих долей, блок «ИИ решает» (только популярный слайм?) |
| 4 | Бонус за неизвестное (UCB) | Три способа × 20 раз × 1 000 гонок |
| 5 | Выбор по состоянию (контекстный бандит) | Среднее по 15 вариантам (слайм × состояние) |
| Поединок | Только «Мянгиги» · ε-жадность · по состоянию | Одни и те же 1 000 гонок, график печенек |

Проверка (200 000 гонок): возвращаемая доля Мялыш 0.83 · Комочек 1.06 (единственный больше 1) · найден Комочек за 1 000 гонок: UCB 14/20, ε-жадный 9/20, без исследования 4/20 · доход в печеньках: выбор по состоянию +202, только Мялыш −157.

Оригинальные игровые картинки и персонажи (③④ KOEI «Пираты Великой эпохи 2», ⑤ NCsoft «Lineage» — слаймы и NPC) не использовались (только правила и структура, деньги заменены тренировочными фишками и кукисами). Картинки — пиксель-арт, созданный в Genspark (обложки, фон, спрайты, сцены результатов; конверсия в WebP — `build/import_art.py`). Промпты: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## Исправления
- v1.7 (2026-11-27): пиксель-арт для ③ ④ ⑤ — обложки и миниатюры оглавления, стол и кости в «Костях», карточные столы, рубашки карт и мимика дилера-Джуфбота в блэкджеке, трасса слаймов (дорожки и финиш по картинке), пять слаймов (включая прыжковые кадры), сцены результатов трёх игр (обложки результатов в build/game.js). Исправлена раскладка столов на мобильном. Картинка кассы отложена из-за сетки.
- v1.6 (2026-11-27): добавлены ③ Кости «Пиратов Великой эпохи 2», ④ Блэкджек «Пиратов Великой эпохи 2», ⑤ Гонка слаймов (обучение с подкреплением); в оглавлении три карточки (лабиринт — ⑥ в разработке), звуки (кости, карты, слаймы, старт), общие build/game.js·game.css·kgcommon.py, проверки code/check_dice·blackjack·slime.js, три промпта для Genspark. Временная обложка заменится автоматически, когда появятся картинки.
- v1.5 (2026-11-22): облегчённая версия (ai-lab-extend) — шесть блоков формул ассистента в ① и ② переписаны в порядке «словами → картинкой → на числах → формулой (свёрнуто)». Формулы, видимые сразу на экране: ① 36→3, ② 23→2 (без обозначений размера доски, code/formula_count.py). Расчёты в 30-секундном повторении и на этапах чаши переписаны словами. Число тестов и узлов Указателя знаний не изменилось.
- v1.4 (2026-11-21): добавлены звуки (build/sfx.js, без звуковых файлов, через Web Audio) — ② звон монет, ИИ думает/растерян, скольжение монет, успех, фанфары победы, трагичный конец; ① звук установки числа, сигнал нарушения, фанфары при заполнении, результат гонки. Кнопка включения/выключения звука (запоминается в браузере).
- v1.3 (2026-11-21): ② Пиксельная графика игры с монетами — обложка, экран игры «Оставить 1 монету» (портовая таверна, АбаБот, окно диалога, выбор игроков Хару/Сия/Моа, сцена результата), экран стола «Перенос монет» (золотые и серебряные монеты скользят при перемещении), миниатюры карточек оглавления.
- v1.2 (2026-11-21): ① Пиксельная обложка судоку и две сцены (создание миски, гонки) обновлены, миниатюра карточки оглавления заменена.
- v1.1 (2026-11-21): ② Добавлена игра с монетами «Эпоха великих открытий 4», в оглавлении ③ Лабиринт (в разработке) перенесён, ① в конце раздела добавлена ссылка на ②. Стиль общих блоков пояснений вынесен в build/page.css.
- v1.0 (2026-11-21): Оглавление серии и первая публикация ① Судоку.

---

<a id="vi"></a>

# Loạt game với AI

Đây là loạt giải thích trong phòng thí nghiệm, nơi Haru, Sia và Moa, các thành viên trong phòng, trực tiếp chơi và theo dõi cách AI giải cùng game.

- Mục lục loạt: https://adminmrobo.github.io/ai_game_lab/index.vi.html
- Bài viết: Ahn Sangsun (Giám đốc (Công ty) M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Phần | Trò chơi | Chủ đề | Trang |
|---|---|---|---|
| ① | Sudoku | AI giải sudoku như thế nào? — Mô hình năng lượng (nặn bát · lăn bóng) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | Game đồng xu Đại hàng hải 4 | AI tìm nước thắng như thế nào? — Tính ngược từ cuối (cây trò chơi) · Tự chơi để học (học Q) · Tìm mọi nước (tìm theo chiều rộng) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | Xúc xắc Đại hàng hải 2 | AI chọn theo xác suất như thế nào? — Đếm mọi trường hợp (số trường hợp) · Gieo thử để ước lượng (Monte Carlo) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | Blackjack Đại hàng hải 2 | AI quyết định rút hay dừng như thế nào? — Suy từ phía nhà cái · Bảng kỳ vọng (Bellman) · Chơi rồi lấy trung bình (Monte Carlo học) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | Đua slime (phỏng theo trường đua slime Lineage) | Học tăng cường học xác suất chưa biết như thế nào? — Thăm dò và khai thác (ε-tham lam) · Thưởng thêm (UCB) · Xem trạng thái rồi chọn (bandit ngữ cảnh) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | Mê cung | Đang chuẩn bị | — |

## Ngôn ngữ

Loạt này có bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn từ hộp 🌐 Ngôn ngữ ở menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Khi vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` (ví dụ) vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Thư mục
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## Build và kiểm tra
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① Sudoku — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Sudoku là game thế nào | Bảng luyện 4×4, 9×9 dễ · vừa |
| 2 | Đếm phạt | Kính lúp phạt |
| 3 | Dựng hình bát | Vẽ chồng độ cao phạt của mọi đáp án các bảng có 2 đến 6 ô trống |
| 4 | Vì sao gọi là "năng lượng" | Thả bóng thử |
| 5 | Nặn bát (học) | Học bảng phạt |
| 6 | Lăn bóng (suy luận) | Điều chỉnh lắc, mục AI phán đoán |
| Cuộc đua | Haru 0 · Sia 0,45 · Moa 0,9 | Dự đoán, đua, quay 10 ván |

Bài báo gốc: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

Kiểm tra (hạt giống cố định 40 ván): Haru 40/40 ván đều kẹt trong hố nhỏ · Sia 40/40 thành công (trung bình 959 bước) · Moa 0/40

## ② Game đồng xu Đại hàng hải 4 — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Hai game đồng xu (giữ 1 đồng xu · chuyển đồng xu) | — |
| 2 | AbaBot và trò để lại 1 đồng | Chọn số lượng ban đầu và người đi trước, lời gợi ý của Haru |
| 3 | Tính ngược từ cuối (cây trò chơi) | Bảng thắng thua 1~25 đồng, mục AI phán đoán (người đi trước luôn có lợi?) |
| 4 | Tự chơi để học (Q-learning) | Bảng điểm 1~1000 ván, AbaBot và 100 ván |
| 5 | Chuyển đồng xu — tìm mọi nước (tìm theo chiều rộng) | Tự chuyển, bố trí theo nước, kiểm tra bài hướng dẫn |
| Đối đầu | AI được luyện 10 ván của Haru · 100 ván của Sia · 1000 ván của Moa đấu với AbaBot | Dự đoán, đối đầu |

Kiểm tính: ô thua 1, 5, 9, 13, 17, 21, 25 · thắng trung bình trước AbaBot (10 hạt giống) 10 ván 16 / 100 ván 90 / từ 300 ván trở lên 100 · 10 cách xếp trò dời đồng xu, ngắn nhất 2 nước · lời giải năm nước trong phần tóm tắt tìm kiếm: nước thứ 2 là nước thừa, đến nước thứ 4 đã ra bạc bạc vàng vàng vàng.

Không dùng tranh và nhân vật của game gốc (chỉ mô tả luật). Hướng dẫn pixel art: `COVER_PROMPTS_ai_game_coin.md`

## ③ Xúc xắc Đại hàng hải 2 — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Poker năm xúc xắc của ba người (được gieo lại một lần), bảng bộ | — |
| 2 | Ba người ngồi quanh bàn quán rượu | Đấu với AbaBot và ếch ruồi, lời gợi ý của Haru (xác suất thắng chính xác) |
| 3 | Đếm mọi trường hợp | Đếm 7.776 trường hợp, mục AI phán đoán (bộ bài có thứ tự quý như thế nào?) |
| 4 | Chọn xúc xắc để gieo lại (liệt kê đầy đủ) | Xác suất thắng khi giữ theo từng tình huống |
| 5 | Gieo thử để ước lượng (Monte Carlo) | Gieo 10, 100, 1.000 lần rồi so với đường đáp đúng |
| Đối đầu | Cảm · 30 lần · 300 lần · đếm mọi trường hợp | 200 ván giống nhau, tỉ lệ thắng kỳ vọng |

Kiểm tra (hạt giống cố định 1.500 ván, tỷ lệ thắng kỳ vọng): đoán 33,4% · 30 lần 33,2% · 300 lần 35,4% · đếm mọi trường hợp 35,7%. Số trường hợp của hạng bài tung đầu: 6·150·300·240·1.200·1.800·3.600·480 (sảnh < cù lũ, không đôi < một đôi).

## ④ Blackjack Đại hàng hải 2 — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Blackjack chỉ có rút và dừng (nhà cái dừng ở 17, bộ bài vô hạn) | — |
| 2 | Một ván với AbaBot làm nhà cái | Lời gợi ý của Haru (hai kỳ vọng) |
| 3 | Suy từ nhà cái | Phân bố kết quả cuối theo lá bài nhà cái |
| 4 | Bảng kỳ vọng (Bellman) | Bảng rút/dừng, mục AI phán đoán (16 thì luôn dừng?) |
| 5 | Chơi rồi lấy trung bình (Monte Carlo học, bắt đầu thăm dò) | Học 1 nghìn, 10 nghìn, 100 nghìn ván, so với bảng đáp đúng |
| Đối đầu | Bắt chước nhà cái · không bao giờ quá · bảng đã học | Cùng 20 nghìn ván bài, biểu đồ chip tích lũy |

Kiểm tra: khi nhà cái là 6 thì xác suất quá là 42,3% · trung bình mỗi ván bảng tốt nhất −2,42%, bắt chước nhà cái −5,67%, không quá −9,07% · học 100 nghìn ván, trùng đáp đúng 192/200 (trung bình 5 hạt giống).

## ⑤ Đua slime — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Đường đua slime của phòng (5 con, trạng thái, tỉ lệ cố định), bài toán máy đánh bạc nhiều khe | — |
| 2 | Cổ vũ trực tiếp | Màn đua, bảng ghi chép của Haru |
| 3 | Thăm dò và khai thác (ε-tham lam) | ε 0 · 0,1 · 0,3, mở phần thưởng thật, mục AI phán đoán (chỉ con đang nổi?) |
| 4 | Thưởng thêm (UCB) | Ba cách × 20 lần × 1.000 cuộc đua |
| 5 | Xem trạng thái rồi chọn (bandit ngữ cảnh) | Trung bình 15 trường hợp (slime × trạng thái) |
| Đối đầu | Chỉ Mallang · ε-tham lam · xem trạng thái | Cùng 1.000 cuộc đua, biểu đồ thu chi bánh quy |

Kiểm chứng (200 nghìn lượt đua): phần thưởng trung bình Malang 0,83 · Mongri 1,06 (duy nhất vượt 1) · với 1.000 lượt tìm được Mongri UCB 14/20, ε-tham lam 9/20, không khám phá 4/20 · cân bằng cookie xem trạng thái +202, chỉ Malang −157.

Không dùng tranh và nhân vật của game gốc (③④ KOEI 「Đại hàng hải 2」, ⑤ NC Soft 「Lineage」 slime và NPC): chỉ mô tả luật và khung (thay tiền bằng chip thực hành, bánh quy). Tranh là pixel art làm bằng Genspark (bìa, nền, sprite, cảnh kết quả, chuyển WebP bằng `build/import_art.py`), hướng dẫn tranh: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## Nội dung đã sửa
- v1.7 (2026-11-27): phản ánh pixel art ③·④·⑤ — thumbnail bìa và mục lục, bàn xúc xắc và hình xúc xắc, bàn bài blackjack, biểu cảm trợ lý AbaBot và mặt sau lá bài, đường đua slime (bố trí làn và vạch đích theo tranh), năm con slime (kèm hình nhảy), cảnh kết quả ba game (lớp phủ kết quả trong build/game.js). Chỉnh bố trí bàn trên màn hình điện thoại. Tranh quầy vé được giữ lại do vấn đề họa tiết lưới.
- v1.6 (2026-11-27): thêm ③ Xúc xắc Đại hàng hải 2 · ④ Blackjack Đại hàng hải 2 · ⑤ Đua slime (học tăng cường), mục lục 3 thẻ (mê cung là ⑥ đang chuẩn bị), hiệu ứng âm thanh (xúc xắc, lá bài, slime, xuất phát), build/game.js · game.css · kgcommon.py dùng chung, kiểm tra code/check_dice · blackjack · slime.js, 3 hướng dẫn tranh Genspark. Bìa tạm tự chuyển khi có tranh.
- v1.5 (2026-11-22): bản giải thích dễ (ai-lab-extend) — viết lại 6 hộp công thức của trợ lý trong ① và ② theo thứ tự 'nói bằng lời → xem bằng hình → thử bằng số → viết công thức (gấp)'. Số công thức hiện trực tiếp: ① 36→3 chỗ, ② 23→2 chỗ (không tính ghi kích thước bảng, code/formula_count.py). Đổi công thức tính trong bước 30 giây ôn tập và nặn bát thành lời. Số câu đố và số nút chỉ mục kiến thức không đổi.
- v1.4 (2026-11-21): thêm hiệu ứng âm thanh (build/sfx.js, tạo bằng Web Audio không cần file âm thanh) — ② tiếng đồng xu leng keng, tiếng suy nghĩ/hoảng của AbaBot, tiếng đồng xu trượt, tiếng thành công, kèn chiến thắng, tiếng thua thảm; ① tiếng đặt số, còi báo vi phạm luật, kèn hoàn thành, kết quả đua. Thêm nút bật/tắt âm thanh (được trình duyệt ghi nhớ).
- v1.3 (2026-11-21): ② Đã thêm pixel art trò chơi đồng xu — bìa, màn hình trò chơi Giữ lại 1 đồng xu (quán rượu bến cảng, AbaBot, khung hội thoại, chọn nhân vật Haru/Sia/Moa, cảnh kết quả), màn hình bàn Di chuyển đồng xu (đồng vàng và bạc trượt sang vị trí mới), ảnh thu nhỏ thẻ mục lục.
- v1.2 (2026-11-21): ① Đã cập nhật bìa pixel art Sudoku và hai cảnh (tạo bát, đua), thay ảnh thu nhỏ thẻ mục lục.
- v1.1 (2026-11-21): ② Đã thêm trò chơi đồng xu Đại hàng hải 4; mục lục ③ chuyển sang Mê cung (đang chuẩn bị); liên kết ② ở cuối phần ①. Đã tách kiểu khung giải thích chung sang build/page.css.
- v1.0 (2026-11-21): Mục lục loạt bài và công bố đầu tiên ① Sudoku.

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# AIで解くゲームシリーズ

研究室の仲間ハル・シア・モアがプレイヤーになってゲームを実際に解き、AIが同じゲームをどう解くかを追いかける研究室解説シリーズです。

- シリーズ目次: https://adminmrobo.github.io/ai_game_lab/index.ja.html
- 執筆: アン・サンソン (株式会社M-Robo 代表) · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 編 | ゲーム | 主題 | ページ |
|---|---|---|---|
| ① | スドク | AIはスドクをどう解くのか？ — エネルギーモデル(器づくり・ボール転がし) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | 大航海時代4 コインゲーム | AIは必勝法をどう見つけるのか？ — 後ろから考える(ゲーム木)・自分で打ちながら学ぶ(Q学習)・すべての手を探す(幅優先探索) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | 大航海時代2 ダイス | AIは確率でどう選ぶのか？ — すべての場合を数える(場合の数)・転がして見当をつける(モンテカルロ) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | 大航海時代2 ブラックジャック | AIはカードを引くか止めるかをどう決めるのか？ — ディーラーを見抜く・期待値表(ベルマン)・やってみて平均を取る(モンテカルロ学習) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | スライムレース(リネージュのスライム競争場をアレンジ) | 強化学習は知らない確率をどう学ぶのか？ — 探索と活用(ε-greedy)・おまけをあげる(UCB)・状態を見て選ぶ(文脈バンディット) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | 迷路 | 準備中 | — |

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合にその言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## フォルダ
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## ビルドと検算
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① スドク — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | スドクはどんなゲームか | 4×4の練習盤、9×9の易しい・普通 |
| 2 | ペナルティを数える | ペナルティの虫眼鏡 |
| 3 | 器の形にする | 空きマス2〜6個の盤のすべての答えを、ペナルティの高さで立てる |
| 4 | なぜ「エネルギー」なのか | ボールを置いてみる |
| 5 | 器づくり(学習) | ペナルティ表を学ぶ |
| 6 | ボール転がし(推論) | 揺らしの調整、AI判断コーナー |
| レース | ハル 0 · シア 0.45 · モア 0.9 | 予測、レース、10回ずつ回してみる |

元の論文: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

検算(種を固定した40回): ハル 40回すべて小さな窪みに閉じ込め · シア 40/40成功(平均959歩) · モア 0/40

## ② 大航海時代4 コインゲーム — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | コインゲーム2種類(コインを1枚残す・コインを動かす) | — |
| 2 | 主判ボットとコインを1枚残す | 開始枚数・先攻の選び方、ハルのヒント |
| 3 | 後ろから考える(ゲーム木) | 1〜25枚の勝敗表、AI判断コーナー(先攻は必ず有利?) |
| 4 | 自分で打ちながら学ぶ(Q学習) | 点数表1〜1000回、主判ボットと100回 |
| 5 | コインを動かす — すべての手を探す(幅優先探索) | 自分で動かす、手ごとの配置、攻略記事の検算 |
| 対決 | ハル10回 · シア100回 · モア1000回で育てたAI 対 主判ボット | 予測、対決 |

検算: 負ける位置 1, 5, 9, 13, 17, 21, 25 · 主判ボット相手の平均勝利(種10個) 10回16 / 100回90 / 300回以上100 · コインを動かす配置10通り、最短2手 · 検索要約の5手の解説は2手目が無駄手、4手目で既に銀銀金金金。

原作ゲームの絵・人物絵は使っていません(ルールのみ説明)。ピクセルアートの指示文: `COVER_PROMPTS_ai_game_coin.md`

## ③ 大航海時代2 ダイス — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | サイコロ5個のポーカー(3人、1回振り直し)、役の表 | — |
| 2 | 酒場のテーブルの3人 | 主判ボット・ショウジョウバエ研究員と対戦、ハルのヒント(正確な勝率) |
| 3 | すべての場合を数える | 7,776通りを数える、AI判断コーナー(役は貴重な順?) |
| 4 | 振り直すサイコロを選ぶ(完全列挙) | 場面ごとに残すたびの勝率 |
| 5 | 転がして見当をつける(モンテカルロ) | 10・100・1,000回ずつ転がし、正解の線と比べる |
| 対決 | 勘 · 30回 · 300回 · すべての場合を数える | 同じ200戦、期待勝率 |

検算(種を固定した1,500戦、期待勝率): 勘 33.4% · 30回 33.2% · 300回 35.4% · すべての場合を数える 35.7%。最初の振りの役の場合の数 6・150・300・240・1,200・1,800・3,600・480(ストレート < フルハウス、ノーペア < ワンペア)。

## ④ 大航海時代2 ブラックジャック — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | 引く・止めるだけのブラックジャック(ディーラーは17で止まる、無限デッキ) | — |
| 2 | ディーラーの主判ボットと1ゲーム | ハルのヒント(二つの期待値) |
| 3 | ディーラーを見抜く | ディーラーのカードごとの最終結果の分布 |
| 4 | 期待値表(ベルマン) | 引く・止める表、AI判断コーナー(16なら必ず止める?) |
| 5 | やってみて平均を取る(モンテカルロ学習、探索スタート) | 1千・1万・10万ゲームの学習、正解の表と比べる |
| 対決 | ディーラーのまね · 絶対にバーストしない · 覚えた表 | 同じカード2万ゲーム、累積チップのグラフ |

検算: ディーラー6のときバーストする確率 42.3% · 1ゲームあたりの平均が最も良い表 −2.42%、ディーラーのまね −5.67%、バーストしない −9.07% · 10万ゲーム学習の表の正解一致 192/200(種5個の平均)。

## ⑤ スライムレース — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | 研究室のスライム競争場(5匹、状態、固定オッズ)、多腕スロットマシンの問題 | — |
| 2 | 自分で応援する | レースの画面、ハルの記録表 |
| 3 | 探索と活用(ε-greedy) | ε 0・0.1・0.3、本当の取り分を開いてみる、AI判断コーナー(人気のスライムだけ?) |
| 4 | おまけをあげる(UCB) | 3つの方法 × 20回 × 1,000回のレース |
| 5 | 状態を見て選ぶ(文脈バンディット) | (スライム × 状態)15通りの平均 |
| 対決 | モンモンだけ · ε-greedy · 状態を見て | 同じ1,000回のレース、クッキーの収支グラフ |

検算(20万回のレース): 返ってくる取り分 モンモン 0.83 · モンゴ 1.06(唯一1を超える) · 1,000回でモンゴを見つけた率 UCB 14/20、ε-greedy 9/20、探索なし 4/20 · クッキーの収支 状態を見る +202、モンモンだけ −157。

原作ゲームの絵・人物(③④ KOEI『大航海時代2』、⑤ NCSOFT『リネージュ』のスライムとNPC)は使っていません(ルールや枠組みのみ説明、お金の代わりに練習チップ・クッキー)。絵はGensparkで作ったピクセルアート(表紙・背景・スプライト・結果の場面、`build/import_art.py`でWebP変換)、絵の指示文: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## 修正内容
- v1.7 (2026-11-27): ③・④・⑤ のピクセルアートを反映 — 表紙・目次サムネイル、ダイスのテーブルとサイコロの絵、ブラックジャックのカードのテーブル・ディーラー主判ボットの表情・カードの裏面、スライム競争場(絵に合わせてレーン・ゴールラインを配置)・スライム5匹(跳ねる絵を含む)、3編の結果の場面(build/game.jsの結果の覆い)。スマホ画面のテーブル配置を整理。窓口の絵は格子模様の問題で保留。
- v1.6 (2026-11-27): ③ 大航海時代2 ダイス · ④ 大航海時代2 ブラックジャック · ⑤ スライムレース(強化学習) を追加、目次カード3枚(迷路は⑥ 準備中)、効果音(サイコロ・カード・スライム・スタート)、共通の build/game.js · game.css · kgcommon.py、検算 code/check_dice・blackjack・slime.js、Gensparkの絵の指示文3種。仮の表紙は絵が来たら自動で切り替わる。
- v1.5 (2026-11-22): やさしい説明版(ai-lab-extend) — ①・② 助手の数式箱6つを「言葉で言うと → 図で見る → 数字で一度 → 式で書くと(折りたたみ)」の順に書き直し。画面にすぐ見える数式表示 ① 36→3か所、② 23→2か所(盤の大きさの表記を除く、code/formula_count.py)。30秒復習・器の段階の計算式を言葉に変えた。クイズ数・知識索引のノード数はそのまま。
- v1.4 (2026-11-21): 効果音を追加(build/sfx.js、音源ファイルなしでWeb Audioにより生成) — ② コインのチャリン・主判ボットの考え中/動揺・コインのすべり・成功・勝利のファンファーレ・無残なゲームオーバー、① 数字を置く音・ルール違反のブザー・完成のファンファーレ・レースの結果。効果音のオン/オフボタン(ブラウザに記憶)。
- v1.3 (2026-11-21): ② コインゲームのピクセルアート反映 — 表紙、1枚残しゲームの画面（港の酒場・アバボット・会話ウィンドウ・プレイヤーのハル／シア／モア選択・結果場面）、コイン移動テーブルの画面（金貨・銀貨がすべって移動）、目次カードのサムネイル。
- v1.2 (2026-11-21): ① 数独のピクセルアート表紙・場面2枚（器づくり、レース）を反映、目次カードのサムネイルを差し替え。
- v1.1 (2026-11-21): ② 大航海時代4のコインゲームを追加、目次 ③ 迷路（準備中）へ移動、① 整理の最後に ② へのリンク。共通の解説ボックスのスタイルを build/page.css に分離。
- v1.0 (2026-11-21): シリーズの目次と ① 数独の初公開。

---

<a id="en"></a>

# AI Game Series

A lab commentary series where lab family members Haru, Sia, and Moa play the games themselves, and then follow how the AI plays the same games.

- Series table of contents: https://adminmrobo.github.io/ai_game_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Episode | Game | Topic | Page |
|---|---|---|---|
| ① | Sudoku | How does AI solve Sudoku? — energy models (building a bowl, rolling a ball) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | Age of Sail 4 coin game | How does AI find a winning strategy? — working backward (game tree), learning by self-play (Q-learning), finding all moves (breadth-first search) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | Age of Sail 2 Dice | How does AI choose with probability? — counting all cases (combinatorics), estimating by rolling (Monte Carlo) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | Age of Sail 2 Blackjack | How does AI decide whether to hit or stand? — working out the dealer, a value table (Bellman), trying and averaging (Monte Carlo learning) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | Slime Race (adapted from the Lineage slime racetrack) | How does reinforcement learning learn unknown probabilities? — exploring vs. using (ε-greedy), giving bonuses (UCB), choosing while seeing the state (contextual bandits) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | Maze | Coming soon | — |

## Language

This series is available in the Korean original and six translated versions.

- How to choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your chosen language is remembered by the browser.
- Automatic switching: on a first visit to the Korean page, if the browser language is supported it moves to that language version. Opening a translated address keeps it as is.
- Add `?lang=en` (for example) to the end of the address to open that language directly.
- Language files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Folder
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## Build and check
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① Sudoku — overview
| Step | Content | Try it yourself |
|---|---|---|
| 1 | What kind of game is Sudoku? | 4×4 practice board, 9×9 easy and normal |
| 2 | Counting penalties | Penalty magnifier |
| 3 | Building the bowl shape | Standing all answers of the 2–6 empty-cell board on the penalty height |
| 4 | Why "energy"? | Drop the ball |
| 5 | Building the bowl (learning) | Learning the penalty table |
| 6 | Rolling the ball (inference) | Shaking control, AI judgment corner |
| Race | Haru 0 · Sia 0.45 · Moa 0.9 | Predict, race, run 10 rounds each |

Source paper: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

Check run (40 rounds with fixed seed): Haru 40/40 stuck in a small dip · Sia 40/40 success (average 959 steps) · Moa 0/40

## ② Age of Sail 4 coin game — overview
| Step | Content | Try it yourself |
|---|---|---|
| 1 | Two coin games (leaving one coin, moving coins) | — |
| 2 | AbaBot and the 1-coin-left game | Choosing starting count and who goes first, Haru's tip |
| 3 | Working backward (game tree) | Win/lose table for 1–25 coins, AI judgment corner (does going first always win?) |
| 4 | Learning by playing itself (Q-learning) | Score table for 1–1000 rounds, 100 rounds vs. AbaBot |
| 5 | Moving coins — finding all moves (breadth-first search) | Moving directly, placement by move, strategy guide check |
| Showdown | AIs trained by Haru 10 rounds · Sia 100 rounds · Moa 1000 rounds vs. AbaBot | Predict, showdown |

Check: losing positions 1, 5, 9, 13, 17, 21, 25 · average wins vs. AbaBot (10 seeds) 10 rounds 16 / 100 rounds 90 / 300+ rounds 100 · 10 placements of moving coins, shortest 2 moves · the five-move solution in the search summary wastes a move at move 2 and is already gold-silver-gold-gold-gold by move 4.

The original game's art and character images were not used (only the rules are explained). Pixel-art prompt: `COVER_PROMPTS_ai_game_coin.md`

## ③ Daewohaehae 2 Dice — structure
| Step | Content | Try it yourself |
|---|---|---|
| 1 | Five-dice poker (three players, one re-roll), hand-ranking table | — |
| 2 | The three people at the table | Play against AbaBot and the Fruit Fly; Haru's tip (exact win probability) |
| 3 | Count all outcomes | Counting 7,776 outcomes, the AI judgment corner (is the hand ranking in order of rarity?) |
| 4 | Choosing which dice to re-roll (full enumeration) | Win probability for each keep choice in each situation |
| 5 | Estimate by rolling (Monte Carlo) | Rolling 10, 100, and 1,000 times each and comparing with the exact line |
| Showdown | Guess · 30 times · 300 times · count all outcomes | The same 200 games, expected win rate |

Check (fixed seed, 1,500 games, expected win rate): gut feeling 33.4% · 30 times 33.2% · 300 times 35.4% · counting every case 35.7%. First-roll hand category counts: 6·150·300·240·1,200·1,800·3,600·480 (straight < full house, no pair < one pair).

## ④ Daewohaehae 2 Blackjack — structure
| Step | Content | Try it yourself |
|---|---|---|
| 1 | Blackjack with only hit and stand (dealer stands on 17, infinite deck) | — |
| 2 | One hand against the dealer AbaBot | Haru's tip (two expected values) |
| 3 | Checking the dealer | Final-result distribution by dealer card |
| 4 | Expected-value table (Bellman) | Hit/stand table, AI verdict corner (always stand on 16?) |
| 5 | Play, then average (Monte Carlo learning, exploration starts) | Learn from 1,000, 10,000, and 100,000 games; compare with the answer table |
| Showdown | Imitating the dealer · never busting · the learned table | 20,000 hands of the same cards, cumulative-chip graph |

Check: busting chance when dealer shows 6 is 42.3% · best table average per hand −2.42%, dealer imitation −5.67%, never bust −9.07% · table learned from 100,000 games matches the answer in 192/200 (average over 5 seeds).

## ⑤ Slime Race — structure
| Step | Content | Try it yourself |
|---|---|---|
| 1 | Lab slime racetrack (5 slimes, status, fixed payouts), multi-armed bandit problem | — |
| 2 | Cheer yourself | Race screen, Haru's record sheet |
| 3 | Exploration and exploitation (ε-greedy) | ε 0 · 0.1 · 0.3, reveal true shares, AI verdict corner (only the popular slime?) |
| 4 | Bonus for uncertainty (UCB) | Three methods × 20 times × 1,000 runs |
| 5 | Choose by looking at the status (contextual bandit) | Average over 15 cases (slime × status) |
| Showdown | Only Malang · ε-greedy · status-aware | Cookie balance graph over the same 1,000 runs |

Check (200,000 runs): returned share Mallang 0.83 · Mongle 1.06 (the only one above 1) · found Mongle in 1,000 runs UCB 14/20, ε-greedy 9/20, no exploring 4/20 · cookie balance state-watching +202, Mallang only −157.

The original game's art and characters (③④ KOEI's 'Daewohaehae 2', ⑤ NCSOFT's 'Lineage' slimes and NPCs) were not used (only the rules and framework are explained, with practice chips and cookies instead of money). The art is pixel art made with Genspark (cover, backgrounds, sprites, result scenes, converted to WebP with `build/import_art.py`). Art prompts: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## Revision notes
- v1.7 (2026-11-27): ③④⑤ pixel art added — cover and contents thumbnails, dice table and dice art, blackjack card table, dealer AbaBot expressions, card backs, slime racetrack (lanes and finish line laid out to match the art), five slimes (including jumping frames), result scenes for the three games (result covers in build/game.js). Tidied the table layout for phone screens. The ticket-booth art is on hold due to a grid-pattern problem.
- v1.6 (2026-11-27): added ③ Daewohaehae 2 Dice · ④ Daewohaehae 2 Blackjack · ⑤ Slime Race (reinforcement learning), contents cards for 3 games (the maze is ⑥, in preparation), sound effects (dice, cards, slime, start), shared build/game.js · game.css · kgcommon.py, checks code/check_dice · blackjack · slime.js, three Genspark art prompts. Placeholder covers switch automatically when the art arrives.
- v1.5 (2026-11-22): plain-language edition (ai-lab-extend) — the six assistant formula boxes in ① and ② are rewritten in the order 'say it in words → see it as a picture → try the numbers → write the formula (collapsed)'. Formulas shown directly on screen: ① 36 → 3 places, ② 23 → 2 places (excluding the board-size notes, code/formula_count.py). The calculations in the 30-second review and bowl steps were turned into words. Quiz count and knowledge-index node count unchanged.
- v1.4 (2026-11-21): sound effects added (build/sfx.js, generated with Web Audio, no audio files) — ② coin clink, AbaBot thinking/panic, coin slide, success, victory fanfare, dramatic game over; ① number placement, rule-violation buzzer, completion fanfare, race results. Sound on/off button (remembered in the browser).
- v1.3 (2026-11-21): ② Added pixel art to the coin game — cover, the one-coin-left game screen (harbor tavern, AbaBot, dialogue box, choosing Haru/Sia/Moa as player, result scene), the coin-moving table screen (gold and silver coins sliding), and the index card thumbnail.
- v1.2 (2026-11-21): ① Added pixel-art Sudoku cover and two scenes (making a bowl, the race) and replaced the index card thumbnail.
- v1.1 (2026-11-21): ② Added the Age of Sail 4 coin game; moved ③ Maze (in preparation) in the index; added a ② link at the end of ①. Moved the shared commentary box style into build/page.css.
- v1.0 (2026-11-21): Series index and the first release of ① Sudoku.

---

<a id="zh"></a>

# 用 AI 玩游戏系列

这是一个实验室讲解系列：实验室成员 Haru、Sia、Moa 作为玩家亲自试玩游戏，并跟着看 AI 如何玩同一个游戏。

- 系列目录：https://adminmrobo.github.io/ai_game_lab/index.zh.html
- 作者：安尚善（(株)M-Robo CEO） · [作者介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 篇 | 游戏 | 主题 | 页面 |
|---|---|---|---|
| ① | 数独 | AI 是怎样解数独的？— 能量模型（造碗、滚球） | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | 大航海时代 4 硬币游戏 | AI 怎样找到必胜法？— 从后往前推（博弈树）、自己下棋学习（Q 学习）、找出所有走法（广度优先搜索） | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | 大航海时代 2 骰子 | AI 怎样用概率做选择？— 数完所有情况（组合数）、掷着估计（蒙特卡洛） | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | 大航海时代 2 二十一点 | AI 怎样决定要不要拿牌？— 看庄家、期望值表（贝尔曼）、玩过后取平均（蒙特卡洛学习） | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | 史莱姆赛跑（改编自天堂史莱姆赛场） | 强化学习怎样学习未知的概率？— 探索与利用（ε-贪心）、给奖励（UCB）、看状态再选（上下文赌博机） | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | 迷宫 | 筹备中 | — |

## 语言

本系列有韩文原版和 6 种外文版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是支持的语言，会切换到对应语言版。若通过译文网址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 文件夹
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## 构建与校验
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① 数独 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 数独是怎样的游戏 | 4×4 练习板，9×9 简单·普通 |
| 2 | 数罚分 | 罚分放大镜 |
| 3 | 做成碗的形状 | 把 2～6 个空格的所有答案按罚分高度排成碗 |
| 4 | 为什么叫“能量” | 放球试试 |
| 5 | 造碗（学习） | 学习罚分表 |
| 6 | 滚球（推理） | 调节摇晃，AI 判断角 |
| 赛跑 | Haru 0 · Sia 0.45 · Moa 0.9 | 预测、赛跑、各跑 10 局看看 |

基础论文：Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

校验（固定种子 40 局）：Haru 40 局全部困在小洼地 · Sia 40/40 成功（平均 959 步） · Moa 0/40

## ② 大航海时代 4 硬币游戏 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 两种硬币游戏（留下 1 枚硬币·移动硬币） | — |
| 2 | 算盘宝与留下 1 枚硬币 | 设定起始数量、选择先手，Haru 的提示 |
| 3 | 从后往前推（博弈树） | 1～25 枚的胜负表，AI 判断角（先手一定有利？） |
| 4 | 自己下棋学习（Q 学习） | 1～1000 局的得分表，与算盘宝下 100 局 |
| 5 | 移动硬币 — 找出所有走法（广度优先搜索） | 亲手移动、各走法的布局、攻略文章校验 |
| 对决 | 用 Haru 10 局·Sia 100 局·Moa 1000 局培养的 AI 对战算盘宝 | 预测、对决 |

校验：输的位置 1, 5, 9, 13, 17, 21, 25 · 与算盘宝对战的平均胜利（10 个种子）10 局 16 / 100 局 90 / 300 局以上 100 · 移动硬币布局 10 种，最短 2 步 · 搜索摘要中的五步解法中第 2 步是废棋，第 4 步已经是银银金金金。

没有使用原作游戏的画面和人物图（只说明规则）。像素画提示词：`COVER_PROMPTS_ai_game_coin.md`

## ③ 大航海时代 2 骰子 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 五颗骰子扑克（三位玩家，可重掷一次），牌型表 | — |
| 2 | 酒馆桌上的三个人 | 与算盘宝和果蝇对战，Haru 的提示（精确获胜概率） |
| 3 | 数完所有情况 | 数出7,776种，AI判断角（牌型按珍贵顺序？） |
| 4 | 选择重掷的骰子（完全枚举） | 各局面保留时的获胜概率 |
| 5 | 掷着估计（蒙特卡洛） | 各掷10·100·1,000次与正确线比较 |
| 对决 | 感觉 · 30 次 · 300 次 · 数完所有情况 | 同样 200 局，期望胜率 |

验算（固定种子1,500局，期望胜率）：凭感觉33.4% · 30次33.2% · 300次35.4% · 全部计数35.7%。首掷牌型情况数 6·150·300·240·1,200·1,800·3,600·480（顺子 < 葫芦，无对子 < 一对）。

## ④ 大航海时代 2 二十一点 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 只有要牌与停牌的二十一点（庄家 17 停牌，无限牌组） | — |
| 2 | 与庄家算盘宝玩一局 | Haru 的提示（两种期望值） |
| 3 | 看庄家 | 各庄家明牌下的最终结果分布 |
| 4 | 期望值表（贝尔曼） | 要牌·停牌表，AI 判断角（16 点一定停牌？） |
| 5 | 玩过后取平均（蒙特卡洛学习，开始探索） | 学习 1 千、1 万、10 万局，与正确答案表比较 |
| 对决 | 模仿庄家 · 绝不爆牌 · 学会的表 | 同样 2 万局，累计筹码图 |

校验：庄家明牌 6 时爆牌概率 42.3% · 每局平均最好的表 −2.42%，模仿庄家 −5.67%，绝不爆牌 −9.07% · 10 万局学习的表与正确答案一致 192/200（5 个种子平均）。

## ⑤ 史莱姆赛跑 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 研究室史莱姆赛场（5 只、状态、固定赔率），多臂老虎机问题 | — |
| 2 | 亲自加油 | 比赛画面，Haru 的记录表 |
| 3 | 探索与利用（ε-贪心） | ε 0·0.1·0.3，打开真实份额，AI 判断角（只选人气最高的？） |
| 4 | 给奖励（UCB） | 三种方法 × 20次 × 1,000场比赛 |
| 5 | 看状态再选（上下文赌博机） | （史莱姆 × 状态）15 种的平均 |
| 对决 | 只选 Mallang · ε-贪心 · 看状态选择 | 同一1,000场比赛，饼干收支图 |

验算（20万场比赛）：返还份额 软糖 0.83 · 萌萌 1.06（唯一超过1）· 1,000次找到萌萌 UCB 14/20，ε-贪心 9/20，无探索 4/20 · 饼干收支 看状态 +202，软糖只押 −157。

没有使用原作游戏的画面和人物（③④ KOEI《大航海时代 2》，⑤ NC SOFT《天堂》的史莱姆和 NPC）（只说明规则与框架，用练习筹码与饼干代替金钱）。画面是用 Genspark 制作的像素画（封面·背景·精灵·结果场景，通过 `build/import_art.py` 转换为 WebP），画面提示词：`COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## 修改内容
- v1.7（2026-11-27）：③·④·⑤ 加入像素画——封面与目录缩略图，骰子桌与骰子图，二十一点牌桌·庄家算盘宝表情·牌背，史莱姆赛场（按画面调整赛道和终点线位置）·五只史莱姆（含跳跃画面），三篇结果场景（build/game.js 的结果遮罩）。整理手机屏幕的桌面布局。售票处画面因网格图案问题暂缓。
- v1.6（2026-11-27）：新增 ③ 大航海时代 2 骰子 · ④ 大航海时代 2 二十一点 · ⑤ 史莱姆赛跑（强化学习），目录卡片增至 3 张（迷宫为 ⑥ 筹备中），音效（骰子、卡牌、史莱姆、起跑），公共 build/game.js·game.css·kgcommon.py，校验 code/check_dice·blackjack·slime.js，Genspark 画面提示词 3 份。临时封面在画面完成后自动切换。
- v1.5（2026-11-22）：简易讲解版（ai-lab-extend）——①·② 助手公式框 6 个改为“用话说 → 用图看 → 用数字试一次 → 用公式写（可折叠）”的顺序。屏幕上直接显示的公式 ① 36→3 处，② 23→2 处（不含棋盘大小标记，code/formula_count.py）。把 30 秒复习和碗的步骤中的计算式改为文字描述。测验题数和知识索引节点数不变。
- v1.4（2026-11-21）：加入音效（build/sfx.js，无需音频文件，用 Web Audio 生成）——② 硬币叮当、算盘宝思考/慌张、硬币滑动、成功、胜利号角，以及悲壮的游戏结束音；① 放置数字音、违规蜂鸣、完成号角、赛跑结果音。加入音效开/关按钮（记在浏览器中）。
- v1.3 (2026-11-21):② 硬币游戏像素画已加入——封面、一枚硬币留存游戏画面（港口酒馆、算盘宝、对话窗口、玩家哈鲁/西娅/茉雅选择、结果场景）、硬币移动桌面画面（金币、银币滑动移动），以及目录卡片缩略图。
- v1.2 (2026-11-21):① 数独像素画封面及场景两张（做碗、蕾丝）已加入，目录卡片缩略图已更换。
- v1.1 (2026-11-21):② 大航海时代4硬币游戏已加入；目录③迷宫（准备中）已移动；①整理结尾添加了②的链接。公共解说框样式已分离至 build/page.css。
- v1.0 (2026-11-21):系列目录及①数独首次公开。

---

<a id="ja"></a>

# AIで解くゲームシリーズ

研究室の仲間ハル・シア・モアがプレイヤーになってゲームを実際に解き、AIが同じゲームをどう解くかを追いかける研究室解説シリーズです。

- シリーズ目次: https://adminmrobo.github.io/ai_game_lab/index.ja.html
- 執筆: アン・サンソン (株式会社M-Robo 代表) · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 編 | ゲーム | 主題 | ページ |
|---|---|---|---|
| ① | スドク | AIはスドクをどう解くのか？ — エネルギーモデル(器づくり・ボール転がし) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | 大航海時代4 コインゲーム | AIは必勝法をどう見つけるのか？ — 後ろから考える(ゲーム木)・自分で打ちながら学ぶ(Q学習)・すべての手を探す(幅優先探索) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | 大航海時代2 ダイス | AIは確率でどう選ぶのか？ — すべての場合を数える(場合の数)・転がして見当をつける(モンテカルロ) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | 大航海時代2 ブラックジャック | AIはカードを引くか止めるかをどう決めるのか？ — ディーラーを見抜く・期待値表(ベルマン)・やってみて平均を取る(モンテカルロ学習) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | スライムレース(リネージュのスライム競争場をアレンジ) | 強化学習は知らない確率をどう学ぶのか？ — 探索と活用(ε-greedy)・おまけをあげる(UCB)・状態を見て選ぶ(文脈バンディット) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | 迷路 | 準備中 | — |

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合にその言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## フォルダ
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## ビルドと検算
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① スドク — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | スドクはどんなゲームか | 4×4の練習盤、9×9の易しい・普通 |
| 2 | ペナルティを数える | ペナルティの虫眼鏡 |
| 3 | 器の形にする | 空きマス2〜6個の盤のすべての答えを、ペナルティの高さで立てる |
| 4 | なぜ「エネルギー」なのか | ボールを置いてみる |
| 5 | 器づくり(学習) | ペナルティ表を学ぶ |
| 6 | ボール転がし(推論) | 揺らしの調整、AI判断コーナー |
| レース | ハル 0 · シア 0.45 · モア 0.9 | 予測、レース、10回ずつ回してみる |

元の論文: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

検算(種を固定した40回): ハル 40回すべて小さな窪みに閉じ込め · シア 40/40成功(平均959歩) · モア 0/40

## ② 大航海時代4 コインゲーム — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | コインゲーム2種類(コインを1枚残す・コインを動かす) | — |
| 2 | 主判ボットとコインを1枚残す | 開始枚数・先攻の選び方、ハルのヒント |
| 3 | 後ろから考える(ゲーム木) | 1〜25枚の勝敗表、AI判断コーナー(先攻は必ず有利?) |
| 4 | 自分で打ちながら学ぶ(Q学習) | 点数表1〜1000回、主判ボットと100回 |
| 5 | コインを動かす — すべての手を探す(幅優先探索) | 自分で動かす、手ごとの配置、攻略記事の検算 |
| 対決 | ハル10回 · シア100回 · モア1000回で育てたAI 対 主判ボット | 予測、対決 |

検算: 負ける位置 1, 5, 9, 13, 17, 21, 25 · 主判ボット相手の平均勝利(種10個) 10回16 / 100回90 / 300回以上100 · コインを動かす配置10通り、最短2手 · 検索要約の5手の解説は2手目が無駄手、4手目で既に銀銀金金金。

原作ゲームの絵・人物絵は使っていません(ルールのみ説明)。ピクセルアートの指示文: `COVER_PROMPTS_ai_game_coin.md`

## ③ 大航海時代2 ダイス — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | サイコロ5個のポーカー(3人、1回振り直し)、役の表 | — |
| 2 | 酒場のテーブルの3人 | 主判ボット・ショウジョウバエ研究員と対戦、ハルのヒント(正確な勝率) |
| 3 | すべての場合を数える | 7,776通りを数える、AI判断コーナー(役は貴重な順?) |
| 4 | 振り直すサイコロを選ぶ(完全列挙) | 場面ごとに残すたびの勝率 |
| 5 | 転がして見当をつける(モンテカルロ) | 10・100・1,000回ずつ転がし、正解の線と比べる |
| 対決 | 勘 · 30回 · 300回 · すべての場合を数える | 同じ200戦、期待勝率 |

検算(種を固定した1,500戦、期待勝率): 勘 33.4% · 30回 33.2% · 300回 35.4% · すべての場合を数える 35.7%。最初の振りの役の場合の数 6・150・300・240・1,200・1,800・3,600・480(ストレート < フルハウス、ノーペア < ワンペア)。

## ④ 大航海時代2 ブラックジャック — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | 引く・止めるだけのブラックジャック(ディーラーは17で止まる、無限デッキ) | — |
| 2 | ディーラーの主判ボットと1ゲーム | ハルのヒント(二つの期待値) |
| 3 | ディーラーを見抜く | ディーラーのカードごとの最終結果の分布 |
| 4 | 期待値表(ベルマン) | 引く・止める表、AI判断コーナー(16なら必ず止める?) |
| 5 | やってみて平均を取る(モンテカルロ学習、探索スタート) | 1千・1万・10万ゲームの学習、正解の表と比べる |
| 対決 | ディーラーのまね · 絶対にバーストしない · 覚えた表 | 同じカード2万ゲーム、累積チップのグラフ |

検算: ディーラー6のときバーストする確率 42.3% · 1ゲームあたりの平均が最も良い表 −2.42%、ディーラーのまね −5.67%、バーストしない −9.07% · 10万ゲーム学習の表の正解一致 192/200(種5個の平均)。

## ⑤ スライムレース — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | 研究室のスライム競争場(5匹、状態、固定オッズ)、多腕スロットマシンの問題 | — |
| 2 | 自分で応援する | レースの画面、ハルの記録表 |
| 3 | 探索と活用(ε-greedy) | ε 0・0.1・0.3、本当の取り分を開いてみる、AI判断コーナー(人気のスライムだけ?) |
| 4 | おまけをあげる(UCB) | 3つの方法 × 20回 × 1,000回のレース |
| 5 | 状態を見て選ぶ(文脈バンディット) | (スライム × 状態)15通りの平均 |
| 対決 | モンモンだけ · ε-greedy · 状態を見て | 同じ1,000回のレース、クッキーの収支グラフ |

検算(20万回のレース): 返ってくる取り分 モンモン 0.83 · モンゴ 1.06(唯一1を超える) · 1,000回でモンゴを見つけた率 UCB 14/20、ε-greedy 9/20、探索なし 4/20 · クッキーの収支 状態を見る +202、モンモンだけ −157。

原作ゲームの絵・人物(③④ KOEI『大航海時代2』、⑤ NCSOFT『リネージュ』のスライムとNPC)は使っていません(ルールや枠組みのみ説明、お金の代わりに練習チップ・クッキー)。絵はGensparkで作ったピクセルアート(表紙・背景・スプライト・結果の場面、`build/import_art.py`でWebP変換)、絵の指示文: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## 修正内容
- v1.7 (2026-11-27): ③・④・⑤ のピクセルアートを反映 — 表紙・目次サムネイル、ダイスのテーブルとサイコロの絵、ブラックジャックのカードのテーブル・ディーラー主判ボットの表情・カードの裏面、スライム競争場(絵に合わせてレーン・ゴールラインを配置)・スライム5匹(跳ねる絵を含む)、3編の結果の場面(build/game.jsの結果の覆い)。スマホ画面のテーブル配置を整理。窓口の絵は格子模様の問題で保留。
- v1.6 (2026-11-27): ③ 大航海時代2 ダイス · ④ 大航海時代2 ブラックジャック · ⑤ スライムレース(強化学習) を追加、目次カード3枚(迷路は⑥ 準備中)、効果音(サイコロ・カード・スライム・スタート)、共通の build/game.js · game.css · kgcommon.py、検算 code/check_dice・blackjack・slime.js、Gensparkの絵の指示文3種。仮の表紙は絵が来たら自動で切り替わる。
- v1.5 (2026-11-22): やさしい説明版(ai-lab-extend) — ①・② 助手の数式箱6つを「言葉で言うと → 図で見る → 数字で一度 → 式で書くと(折りたたみ)」の順に書き直し。画面にすぐ見える数式表示 ① 36→3か所、② 23→2か所(盤の大きさの表記を除く、code/formula_count.py)。30秒復習・器の段階の計算式を言葉に変えた。クイズ数・知識索引のノード数はそのまま。
- v1.4 (2026-11-21): 効果音を追加(build/sfx.js、音源ファイルなしでWeb Audioにより生成) — ② コインのチャリン・主判ボットの考え中/動揺・コインのすべり・成功・勝利のファンファーレ・無残なゲームオーバー、① 数字を置く音・ルール違反のブザー・完成のファンファーレ・レースの結果。効果音のオン/オフボタン(ブラウザに記憶)。
- v1.3 (2026-11-21): ② コインゲームのピクセルアート反映 — 表紙、1枚残しゲームの画面（港の酒場・アバボット・会話ウィンドウ・プレイヤーのハル／シア／モア選択・結果場面）、コイン移動テーブルの画面（金貨・銀貨がすべって移動）、目次カードのサムネイル。
- v1.2 (2026-11-21): ① 数独のピクセルアート表紙・場面2枚（器づくり、レース）を反映、目次カードのサムネイルを差し替え。
- v1.1 (2026-11-21): ② 大航海時代4のコインゲームを追加、目次 ③ 迷路（準備中）へ移動、① 整理の最後に ② へのリンク。共通の解説ボックスのスタイルを build/page.css に分離。
- v1.0 (2026-11-21): シリーズの目次と ① 数独の初公開。

---

<a id="uz"></a>

# AI bilan oʻynab oʻrganing seriyasi

Laboratoriya a’zolari Haru, Sia va Moa o‘yinchi sifatida o‘yinni o‘zlari yechadi, sun’iy intellekt xuddi shu o‘yinni qanday yechishini kuzatadi — laboratoriya sharhi seriyasi.

- Seriya mundarijasi: https://adminmrobo.github.io/ai_game_lab/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Qism | O‘yin | Mavzu | Sahifa |
|---|---|---|---|
| ① | Sudoku | Sun’iy intellekt sudokuni qanday yechadi? — Energiya modeli (idish yasash · to‘p dumalatish) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | Dengiz asri 4 tanga o‘yini | Sun’iy intellekt g‘alaba yo‘lini qanday topadi? — Orqadan hisoblash (o‘yin daraxti) · o‘zini o‘zi o‘ynab o‘rganish (Q-o‘rganish) · barcha yurishlarni topish (kenglik bo‘yicha qidirish) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | Dengiz asri 2 zar o‘yini | Sun’iy intellekt ehtimollikni qanday tanlaydi? — barcha holatlarni sanash (kombinatorika) · tashlab baholash (Monte-Karlo) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | Dengiz asri 2 blekjek | Sun’iy intellekt olish yoki to‘xtashni qanday hal qiladi? — dilerni hisoblash · qiymatlar jadvali (Bellman) · o‘ynab o‘rtacha olish (Monte-Karlo o‘rganish) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | Shilimshiq poygasi (Lineage shilimshiq poyga maydonidan moslashtirilgan) | Mustahkamlovchi o‘rganish noma’lum ehtimollikni qanday o‘rganadi? — izlash va foydalanish (ε-ochko‘z) · bonus berish (UCB) · holatga qarab tanlash (kontekstli bandit) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | Labirint | Tayyorlanmoqda | — |

## Til

Bu seriya asl koreys nusxasi va 6 ta tilda ko‘rinishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxati yoki pastki o‘ng burchakdagi 🌐 belgidan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreys sahifasiga birinchi marta kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi nusxaga o‘tiladi. Tarjima manzili orqali kirsangiz, o‘sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, shu tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Papka
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## Yig‘ish va tekshirish
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① Sudoku — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Sudoku qanday o‘yin | 4×4 mashq taxtasi, 9×9 oson va o‘rta |
| 2 | Jarimalarni sanash | Jarima ko‘zoynagi |
| 3 | Idish shaklida yasash | 2–6 bo‘sh joyli taxtaning barcha javoblarini jarima balandligida qurish |
| 4 | Nega "energiya" | To‘p qo‘yib ko‘ring |
| 5 | Idish yasash (o‘rganish) | Jarimalar jadvalini o‘rganish |
| 6 | To‘p dumalatish (xulosa) | Silkitishni sozlash, AI qaror burchagi |
| Poyga | Haru 0 · Sia 0,45 · Moa 0,9 | Bashorat, poyga, 10 martadan aylantirib ko‘rish |

Asosiy maqola: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

Tekshiruv (urug‘ qotirilgan 40 o‘yin): Haru 40 tasi kichik chuqurchada qoldi · Sia 40/40 muvaffaqiyat (o‘rtacha 959 qadam) · Moa 0/40

## ② Dengiz asri 4 tanga o‘yini — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Tanga o‘yinining ikki turi (1 tanga qoldirish · tanga ko‘chirish) | — |
| 2 | Ajdarbot va 1 tangani qoldirish | Boshlang‘ich sonini va birinchi yurishni tanlash, Haruning maslahati |
| 3 | Orqadan hisoblash (o‘yin daraxti) | 1–25 tanga g‘alaba/mag‘lubiyat jadvali, AI qaror burchagi (birinchi yurish doim foydalimi?) |
| 4 | O‘zini o‘ynab o‘rganish (Q-o‘rganish) | 1–1000 o‘yin ball jadvali, Ababot bilan 100 o‘yin |
| 5 | Tanga ko‘chirish — barcha yurishlarni topish (kenglik bo‘yicha qidirish) | Qo‘lda ko‘chirish, har yurishning joylashuvi, maqola tekshiruvi |
| Duel | Haru 10 o‘yin · Sia 100 o‘yin · Moa 1000 o‘yin bilan o‘rgatilgan AI va Ababot | Bashorat, duel |

Tekshiruv: yutqazadigan joylar 1, 5, 9, 13, 17, 21, 25 · Ababotga qarshi o‘rtacha g‘alaba (10 urug‘) 10 o‘yin 16 / 100 o‘yin 90 / 300 va undan ko‘p 100 · tanga ko‘chirish 10 xil joylashuv, eng qisqa 2 yurish · qidiruv xulosasidagi besh yurish yechimi 2-yurishda behuda, 4-yurishda oltin-oltin-oltin-kumush-kumush allaqachon.

Asl o‘yin rasmlari va qahramon rasmlari ishlatilmagan (faqat qoidalar tushuntirilgan). Piksel-art ko‘rsatma: `COVER_PROMPTS_ai_game_coin.md`

## ③ Dengiz asri 2 zar o‘yini — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Besh zarli poker (uch kishi, bir marta qayta tashlash), hadlar jadvali | — |
| 2 | Port stolidagi uch kishi | Ababot va chivinlar bilan o‘yin, Haruning maslahati (aniq g‘alaba ehtimoli) |
| 3 | Barcha holatlarni sanash | 7 776 ta holatni sanash, AI hukm burchagi (kombinatsiyalar qadri?) |
| 4 | Qayta tashlanadigan zarlarni tanlash (to‘liq sanash) | Har bir qoldirish holatining g‘alaba ehtimoli |
| 5 | Tashlab baholash (Monte-Karlo) | 10·100·1 000 marta tashlab, toʻgʻri chiziq bilan solishtirish |
| Duel | His · 30 marta · 300 marta · barcha holatlarni sanash | Bir xil 200 o‘yin, kutilgan g‘alaba foizi |

Tekshiruv (urugʻ belgilangan 1 500 oʻyin, kutilgan gʻalaba ulushi): sezgi 33,4% · 30 marta 33,2% · 300 marta 35,4% · hamma holatni sanash 35,7%. Birinchi tashlash kombinatsiyalari soni 6·150·300·240·1 200·1 800·3 600·480 (strit < fulhaus, yuqori juftlik < juftlik).

## ④ Dengiz asri 2 blekjek — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Faqat olish va to‘xtash bilan blekjek (diler 17da to‘xtaydi, cheksiz deck) | — |
| 2 | Diler AbaBot bilan bir oʻyin | Haruning maslahati (ikki kutilgan qiymat) |
| 3 | Dilerni hisoblash | Diler kartasiga qarab yakuniy natijalar taqsimoti |
| 4 | Qiymatlar jadvali (Bellman) | Olish/to‘xtash jadvali, AI qaror burchagi (16 bo‘lsa doim to‘xtashmi?) |
| 5 | O‘ynab o‘rtacha olish (Monte-Karlo o‘rganish, izlashni boshlash) | 1ming · 10ming · 100ming o‘yin o‘rganish, to‘g‘ri jadval bilan solishtirish |
| Duel | Dilerga taqlid · hech qachon ortiqcha ketmaslik · o‘rgangan jadval | Bir xil 20 000 o‘yin, yig‘ilgan chip grafigi |

Tekshiruv: diler 6 bo‘lganda ortiqcha ketish ehtimoli 42,3% · bir o‘yin o‘rtacha eng yaxshi jadval −2,42%, diler taqlidi −5,67%, ortiqcha ketmaslik −9,07% · 100 ming o‘yin o‘rgangan jadval to‘g‘ri javobi 192/200 (5 urug‘ o‘rtachasi).

## ⑤ Shilimshiq poygasi — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Laboratoriya shilimshiq poyga maydoni (5 shilimshiq, holat, belgilangan koeffitsiyent), ko‘p yo‘lli slot masalasi | — |
| 2 | Oʻzingiz qoʻllab-quvvatlang | Poyga ekrani, Haruning yozuv jadvali |
| 3 | Izlash va foydalanish (ε-ochko‘z) | ε 0 · 0,1 · 0,3, haqiqiy ulushni ochish, AI qaror burchagi (faqat mashhur shilimshiqmi?) |
| 4 | Bonus berish (UCB) | Uch usul × 20 marta × 1 000 poyga |
| 5 | Holatga qarab tanlash (kontekstli bandit) | (shilimshiq × holat) 15 xil o‘rtacha |
| Duel | Faqat Yumshoq · ε-ochko‘z · holatga qarab | Bir xil 1 000 poyga, kuki balansi grafigi |

Tekshiruv (200 000 poyga): qaytariladigan ulush Yumshoq 0,83 · Moʻngʻiloy 1,06 (yagona 1 dan katta) · 1 000 poyada Moʻngʻiloyni topish UCB 14/20, ε-ochgʻgʻ 9/20, tajribasiz 4/20 · kuki balansi holatni koʻrish +202, faqat Yumshoq −157.

Asl o‘yin rasmlari va qahramonlari (③④ KOEI «Dengiz asri 2», ⑤ NCsoft «Lineage» shilimshiqlari va NPClari) ishlatilmagan (faqat qoidalar va shakl tushuntirilgan, pul o‘rniga o‘quv chiplari va kukilar). Rasmlar Genspark bilan yaratilgan piksel-art (muqova, fon, sprite, natija sahnalari, `build/import_art.py` bilan WebP), rasm ko‘rsatmalari: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## Tuzatilgan joylar
- v1.7 (2026-11-27): ③·④·⑤ piksel-art joriy etildi — muqova va mundarija miniatyuralari, zar stoli va zar rasmlari, blekjek kartalar stoli, diler Ababot ifodasi va karta orqasi, shilimshiq poyga maydoni (rasmga mos yo‘laklar va finish chizig‘i), besh shilimshiq (sakrash rasmi bilan), uchala o‘yin natija sahnalari (build/game.js dagi natija qopqog‘i). Telefon ekranida stol joylashuvi tartibga keltirildi. Kassa rasmi to‘r naqshli muammo tufayli kechiktirildi.
- v1.6 (2026-11-27): ③ Dengiz asri 2 zar o‘yini · ④ Dengiz asri 2 blekjek · ⑤ Shilimshiq poygasi (kuchaytirilgan o‘rganish) qo‘shildi, mundarijada 3 karta (labirint ⑥ tayyorlanmoqda), ovoz effektlari (zar, karta, shilimshiq, start), umumiy build/game.js · game.css · kgcommon.py, tekshiruv code/check_dice · blackjack · slime.js, Genspark rasm ko‘rsatmalari 3 ta. Vaqtinchalik muqova rasm tayyor bo‘lganda avtomatik almashadi.
- v1.5 (2026-11-22): oson tushuntirish varianti (ai-lab-extend) — ①·② da yordamchi formula qutilari 6 ta qayta yozildi: 'so‘z bilan → rasmda ko‘rish → raqam bilan bir marta → formula bilan yozish (yig‘iladi)' tartibida. Ekranda ko‘rinadigan formulalar ①: 36→3 joy, ②: 23→2 joy (taxta o‘lchami yozuvi bundan mustasno, code/formula_count.py). 30 soniyalik takrorlash va idish bosqichidagi hisoblash formulalari so‘z bilan almashtirildi. Savollar soni va bilim indeksi tugunlari o‘zgarmadi.
- v1.4 (2026-11-21): ovoz effektlari qo‘shildi (build/sfx.js, audio fayl yo‘q, Web Audio bilan yaratilgan) — ② tanga jiringlashi, Ababot fikrlashi/xavotiri, tanga sirpanishi, muvaffaqiyat, g‘alaba fanfari, achchiq mag‘lubiyat; ① raqam qo‘yish, qoida buzilishi signali, to‘liq yechim fanfari, poyga natijasi. Ovozni yoqish/o‘chirish tugmasi (brauzerda eslab qolinadi).
- v1.3 (2026-11-21): ② Qirqqa o'yin piksel-san'ati qo'shildi — muqova, bitta tanga qoldirish o'yini ekrani (portdagi meyxona, AbaBot, muloqot oynasi, o'yinchi tanlash — Haru/Sia/Moa — va natija sahnasi), tangalarni ko'chirish stoli ekrani (oltin va kumush tangalar siljiydi), mundarija kartasi miniatyurasi.
- v1.2 (2026-11-21): ① Sudoku piksel-san'atli muqova va 2 ta sahna (idish yasash, poyga) qo'shildi; mundarija kartasi miniatyurasi almashtirildi.
- v1.1 (2026-11-21): ② Buyuk dengiz sayohati 4 tanga o'yini qo'shildi; mundarija ③ labirintga (tayyorlanmoqda) ko'chirildi; ① oxiriga ② ga havola qo'shildi. Umumiy izoh qutisi uslubi build/page.css ga ajratildi.
- v1.0 (2026-11-21): Seriya mundarijasi va ① Sudoku birinchi marta ochildi.

---

<a id="ru"></a>

# Серия «Игры с ИИ»

В этой серии научная лаборатория: Ха-ру, Сия и Моа играют в игры сами, а затем показываются, как ИИ играет в ту же игру.

- Оглавление серии: https://adminmrobo.github.io/ai_game_lab/index.ru.html
- Автор: Ан Сансун (генеральный директор M-Robo) · [о авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Выпуск | Игра | Тема | Страница |
|---|---|---|---|
| ① | Судоку | Как ИИ решает судоку? — модель энергии (лепка чаши · катание шарика) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | Монетная игра из «Пиратов Великой эпохи 4» | Как ИИ находит выигрышную стратегию? — рассуждение с конца (дерево игры) · обучение через самоигру (Q-обучение) · перебор всех ходов (поиск в ширину) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | Кости из «Пиратов Великой эпохи 2» | Как ИИ выбирает по вероятности? — подсчёт всех случаев · прикидка броском (Монте-Карло) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | Блэкджек из «Пиратов Великой эпохи 2» | Как ИИ решает, брать карту или нет? — анализ дилера · таблица ожидаемых значений (Беллман) · обучение на опыте (Монте-Карло) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | Гонка слаймов (адаптация трассы слаймов из «Lineage») | Как обучение с подкреплением учится неизвестным вероятностям? — исследование и использование (ε-жадность) · бонус за неизвестное (UCB) · выбор по состоянию (контекстный бандит) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | Лабиринт | В разработке | — |

## Язык

Эта серия доступна на корейском оригинале и на шести иностранных языках.

- Как выбрать: в меню наверху выберите язык в 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Адрес переводной версии открывается без перехода.
- Добавьте `?lang=en`, как в примере, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Папка
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## Сборка и проверка
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① Судоку — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Что такое судоку | Тренировочная доска 4×4, 9×9 лёгкая и обычная |
| 2 | Подсчёт штрафов | Лупа штрафов |
| 3 | Лепка чаши | Все ответы для досок с 2–6 пустыми ячейками — как высоты чаши |
| 4 | Почему «энергия» | Пусти шарик |
| 5 | Лепка чаши (обучение) | Учим таблицу штрафов |
| 6 | Катание шарика (вывод) | Настройка встряски, блок «ИИ решает» |
| Гонка | Ха-ру 0 · Сия 0.45 · Моа 0.9 | Прогноз, гонка, 10 раундов |

Основная статья: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

Проверка (фиксированный seed, 40 раундов): Ха-ру 40 из 40 застряли в маленькой яме · Сия 40/40 успех (в среднем 959 шагов) · Моа 0/40

## ② Монетная игра из «Пиратов Великой эпохи 4» — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Две монетные игры (оставить 1 монету · передвинуть монеты) | — |
| 2 | Джуфбот и монетная игра «оставь одну» | Выбор количества монет и первого хода, совет Ха-ру |
| 3 | Рассуждение с конца (дерево игры) | Таблица побед/поражений для 1–25 монет, блок «ИИ решает» (первый ход всегда выгоден?) |
| 4 | Обучение через самоигру (Q-обучение) | Таблица очков за 1–1000 партий, Джуфбот и 100 партий |
| 5 | Передвинуть монеты — перебор всех ходов (поиск в ширину) | Ручной ход, расстановка по ходам, проверка по статье |
| Поединок | ИИ, обученный Ха-ру (10 партий), Сией (100) и Моа (1000), против Джуфбота | Прогноз, поединок |

Проверка: проигрышные позиции 1, 5, 9, 13, 17, 21, 25 · средняя победа против Джуфбота (10 семян) 10 партий 16 / 100 партий 90 / 300 и более 100 · расстановка «передвинуть монеты», 10 вариантов, минимум 2 хода · в пятиходовом решении из поиска второй ход — пустой, и на четвёртом уже «ёёё».

Оригинальные игровые картинки и изображения персонажей не использовались (только описание правил). Промпт для пиксель-арта: `COVER_PROMPTS_ai_game_coin.md`

## ③ Кости из «Пиратов Великой эпохи 2» — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Покер с пятью костями (три игрока, одна переброска), таблица комбинаций | — |
| 2 | Три игрока за столом | Игра с Джуфботом и Ко-Ко, совет Ха-ру (точная вероятность) |
| 3 | Подсчёт всех случаев | Перебор 7 776 исходов, блок ИИ-решения (старшинство комбинаций?) |
| 4 | Выбор, какие кости перебросить (полный перебор) | Вероятность победы при каждом варианте оставить кости |
| 5 | Прикидка броском (Монте-Карло) | Бросаем по 10, 100, 1 000 раз и сравниваем с правильным ответом |
| Поединок | Чутьё · 30 раз · 300 раз · подсчёт всех случаев | 200 одинаковых партий, ожидаемый процент побед |

Проверка (фиксированное зерно, 1 500 партий, ожидаемый шанс): интуиция 33.4% · 30 раз 33.2% · 300 раз 35.4% · перебор всех 35.7%. Число исходов первого броска по комбинациям: 6·150·300·240·1 200·1 800·3 600·480 (стрит < фулл-хаус, старшая карта < одна пара).

## ④ Блэкджек из «Пиратов Великой эпохи 2» — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Блэкджек только с «взять» и «стоп» (дилер берёт до 17, колода бесконечная) | — |
| 2 | Партия с дилером Джуфботом | Совет Ха-ру (два ожидаемых значения) |
| 3 | Анализ дилера | Распределение итогов по карте дилера |
| 4 | Таблица ожидаемых значений (Беллман) | Таблица «взять/стоп», блок «ИИ решает» (при 16 всегда стоп?) |
| 5 | Обучение на опыте (Монте-Карло, начало исследования) | Обучение на 1 тыс., 10 тыс. и 100 тыс. раздачах, сравнение с эталонной таблицей |
| Поединок | Имитация дилера · никогда не перебор · выученная таблица | 20 000 одинаковых раздач, график накопленных фишек |

Проверка: при карте дилера 6 перебор 42.3% · средний лучший итог −2.42% за раздачу, имитация дилера −5.67%, без перебора −9.07% · таблица после 100 тыс. раздач совпадает с эталоном в 192/200 (среднее по 5 семенам).

## ⑤ Гонка слаймов — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Лаборатория слаймов (5 слаймов, состояния, фиксированные выплаты), задача с многоруким бандитом | — |
| 2 | Ставить самому | Экран гонки, журнал Ха-ру |
| 3 | Исследование и использование (ε-жадность) | ε 0 · 0.1 · 0.3, раскрытие настоящих долей, блок «ИИ решает» (только популярный слайм?) |
| 4 | Бонус за неизвестное (UCB) | Три способа × 20 раз × 1 000 гонок |
| 5 | Выбор по состоянию (контекстный бандит) | Среднее по 15 вариантам (слайм × состояние) |
| Поединок | Только «Мянгиги» · ε-жадность · по состоянию | Одни и те же 1 000 гонок, график печенек |

Проверка (200 000 гонок): возвращаемая доля Мялыш 0.83 · Комочек 1.06 (единственный больше 1) · найден Комочек за 1 000 гонок: UCB 14/20, ε-жадный 9/20, без исследования 4/20 · доход в печеньках: выбор по состоянию +202, только Мялыш −157.

Оригинальные игровые картинки и персонажи (③④ KOEI «Пираты Великой эпохи 2», ⑤ NCsoft «Lineage» — слаймы и NPC) не использовались (только правила и структура, деньги заменены тренировочными фишками и кукисами). Картинки — пиксель-арт, созданный в Genspark (обложки, фон, спрайты, сцены результатов; конверсия в WebP — `build/import_art.py`). Промпты: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## Исправления
- v1.7 (2026-11-27): пиксель-арт для ③ ④ ⑤ — обложки и миниатюры оглавления, стол и кости в «Костях», карточные столы, рубашки карт и мимика дилера-Джуфбота в блэкджеке, трасса слаймов (дорожки и финиш по картинке), пять слаймов (включая прыжковые кадры), сцены результатов трёх игр (обложки результатов в build/game.js). Исправлена раскладка столов на мобильном. Картинка кассы отложена из-за сетки.
- v1.6 (2026-11-27): добавлены ③ Кости «Пиратов Великой эпохи 2», ④ Блэкджек «Пиратов Великой эпохи 2», ⑤ Гонка слаймов (обучение с подкреплением); в оглавлении три карточки (лабиринт — ⑥ в разработке), звуки (кости, карты, слаймы, старт), общие build/game.js·game.css·kgcommon.py, проверки code/check_dice·blackjack·slime.js, три промпта для Genspark. Временная обложка заменится автоматически, когда появятся картинки.
- v1.5 (2026-11-22): облегчённая версия (ai-lab-extend) — шесть блоков формул ассистента в ① и ② переписаны в порядке «словами → картинкой → на числах → формулой (свёрнуто)». Формулы, видимые сразу на экране: ① 36→3, ② 23→2 (без обозначений размера доски, code/formula_count.py). Расчёты в 30-секундном повторении и на этапах чаши переписаны словами. Число тестов и узлов Указателя знаний не изменилось.
- v1.4 (2026-11-21): добавлены звуки (build/sfx.js, без звуковых файлов, через Web Audio) — ② звон монет, ИИ думает/растерян, скольжение монет, успех, фанфары победы, трагичный конец; ① звук установки числа, сигнал нарушения, фанфары при заполнении, результат гонки. Кнопка включения/выключения звука (запоминается в браузере).
- v1.3 (2026-11-21): ② Пиксельная графика игры с монетами — обложка, экран игры «Оставить 1 монету» (портовая таверна, АбаБот, окно диалога, выбор игроков Хару/Сия/Моа, сцена результата), экран стола «Перенос монет» (золотые и серебряные монеты скользят при перемещении), миниатюры карточек оглавления.
- v1.2 (2026-11-21): ① Пиксельная обложка судоку и две сцены (создание миски, гонки) обновлены, миниатюра карточки оглавления заменена.
- v1.1 (2026-11-21): ② Добавлена игра с монетами «Эпоха великих открытий 4», в оглавлении ③ Лабиринт (в разработке) перенесён, ① в конце раздела добавлена ссылка на ②. Стиль общих блоков пояснений вынесен в build/page.css.
- v1.0 (2026-11-21): Оглавление серии и первая публикация ① Судоку.

---

<a id="vi"></a>

# Loạt game với AI

Đây là loạt giải thích trong phòng thí nghiệm, nơi Haru, Sia và Moa, các thành viên trong phòng, trực tiếp chơi và theo dõi cách AI giải cùng game.

- Mục lục loạt: https://adminmrobo.github.io/ai_game_lab/index.vi.html
- Bài viết: Ahn Sangsun (Giám đốc (Công ty) M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Phần | Trò chơi | Chủ đề | Trang |
|---|---|---|---|
| ① | Sudoku | AI giải sudoku như thế nào? — Mô hình năng lượng (nặn bát · lăn bóng) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | Game đồng xu Đại hàng hải 4 | AI tìm nước thắng như thế nào? — Tính ngược từ cuối (cây trò chơi) · Tự chơi để học (học Q) · Tìm mọi nước (tìm theo chiều rộng) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | Xúc xắc Đại hàng hải 2 | AI chọn theo xác suất như thế nào? — Đếm mọi trường hợp (số trường hợp) · Gieo thử để ước lượng (Monte Carlo) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | Blackjack Đại hàng hải 2 | AI quyết định rút hay dừng như thế nào? — Suy từ phía nhà cái · Bảng kỳ vọng (Bellman) · Chơi rồi lấy trung bình (Monte Carlo học) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | Đua slime (phỏng theo trường đua slime Lineage) | Học tăng cường học xác suất chưa biết như thế nào? — Thăm dò và khai thác (ε-tham lam) · Thưởng thêm (UCB) · Xem trạng thái rồi chọn (bandit ngữ cảnh) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | Mê cung | Đang chuẩn bị | — |

## Ngôn ngữ

Loạt này có bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn từ hộp 🌐 Ngôn ngữ ở menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Khi vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` (ví dụ) vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Thư mục
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## Build và kiểm tra
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① Sudoku — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Sudoku là game thế nào | Bảng luyện 4×4, 9×9 dễ · vừa |
| 2 | Đếm phạt | Kính lúp phạt |
| 3 | Dựng hình bát | Vẽ chồng độ cao phạt của mọi đáp án các bảng có 2 đến 6 ô trống |
| 4 | Vì sao gọi là "năng lượng" | Thả bóng thử |
| 5 | Nặn bát (học) | Học bảng phạt |
| 6 | Lăn bóng (suy luận) | Điều chỉnh lắc, mục AI phán đoán |
| Cuộc đua | Haru 0 · Sia 0,45 · Moa 0,9 | Dự đoán, đua, quay 10 ván |

Bài báo gốc: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

Kiểm tra (hạt giống cố định 40 ván): Haru 40/40 ván đều kẹt trong hố nhỏ · Sia 40/40 thành công (trung bình 959 bước) · Moa 0/40

## ② Game đồng xu Đại hàng hải 4 — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Hai game đồng xu (giữ 1 đồng xu · chuyển đồng xu) | — |
| 2 | AbaBot và trò để lại 1 đồng | Chọn số lượng ban đầu và người đi trước, lời gợi ý của Haru |
| 3 | Tính ngược từ cuối (cây trò chơi) | Bảng thắng thua 1~25 đồng, mục AI phán đoán (người đi trước luôn có lợi?) |
| 4 | Tự chơi để học (Q-learning) | Bảng điểm 1~1000 ván, AbaBot và 100 ván |
| 5 | Chuyển đồng xu — tìm mọi nước (tìm theo chiều rộng) | Tự chuyển, bố trí theo nước, kiểm tra bài hướng dẫn |
| Đối đầu | AI được luyện 10 ván của Haru · 100 ván của Sia · 1000 ván của Moa đấu với AbaBot | Dự đoán, đối đầu |

Kiểm tính: ô thua 1, 5, 9, 13, 17, 21, 25 · thắng trung bình trước AbaBot (10 hạt giống) 10 ván 16 / 100 ván 90 / từ 300 ván trở lên 100 · 10 cách xếp trò dời đồng xu, ngắn nhất 2 nước · lời giải năm nước trong phần tóm tắt tìm kiếm: nước thứ 2 là nước thừa, đến nước thứ 4 đã ra bạc bạc vàng vàng vàng.

Không dùng tranh và nhân vật của game gốc (chỉ mô tả luật). Hướng dẫn pixel art: `COVER_PROMPTS_ai_game_coin.md`

## ③ Xúc xắc Đại hàng hải 2 — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Poker năm xúc xắc của ba người (được gieo lại một lần), bảng bộ | — |
| 2 | Ba người ngồi quanh bàn quán rượu | Đấu với AbaBot và ếch ruồi, lời gợi ý của Haru (xác suất thắng chính xác) |
| 3 | Đếm mọi trường hợp | Đếm 7.776 trường hợp, mục AI phán đoán (bộ bài có thứ tự quý như thế nào?) |
| 4 | Chọn xúc xắc để gieo lại (liệt kê đầy đủ) | Xác suất thắng khi giữ theo từng tình huống |
| 5 | Gieo thử để ước lượng (Monte Carlo) | Gieo 10, 100, 1.000 lần rồi so với đường đáp đúng |
| Đối đầu | Cảm · 30 lần · 300 lần · đếm mọi trường hợp | 200 ván giống nhau, tỉ lệ thắng kỳ vọng |

Kiểm tra (hạt giống cố định 1.500 ván, tỷ lệ thắng kỳ vọng): đoán 33,4% · 30 lần 33,2% · 300 lần 35,4% · đếm mọi trường hợp 35,7%. Số trường hợp của hạng bài tung đầu: 6·150·300·240·1.200·1.800·3.600·480 (sảnh < cù lũ, không đôi < một đôi).

## ④ Blackjack Đại hàng hải 2 — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Blackjack chỉ có rút và dừng (nhà cái dừng ở 17, bộ bài vô hạn) | — |
| 2 | Một ván với AbaBot làm nhà cái | Lời gợi ý của Haru (hai kỳ vọng) |
| 3 | Suy từ nhà cái | Phân bố kết quả cuối theo lá bài nhà cái |
| 4 | Bảng kỳ vọng (Bellman) | Bảng rút/dừng, mục AI phán đoán (16 thì luôn dừng?) |
| 5 | Chơi rồi lấy trung bình (Monte Carlo học, bắt đầu thăm dò) | Học 1 nghìn, 10 nghìn, 100 nghìn ván, so với bảng đáp đúng |
| Đối đầu | Bắt chước nhà cái · không bao giờ quá · bảng đã học | Cùng 20 nghìn ván bài, biểu đồ chip tích lũy |

Kiểm tra: khi nhà cái là 6 thì xác suất quá là 42,3% · trung bình mỗi ván bảng tốt nhất −2,42%, bắt chước nhà cái −5,67%, không quá −9,07% · học 100 nghìn ván, trùng đáp đúng 192/200 (trung bình 5 hạt giống).

## ⑤ Đua slime — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Đường đua slime của phòng (5 con, trạng thái, tỉ lệ cố định), bài toán máy đánh bạc nhiều khe | — |
| 2 | Cổ vũ trực tiếp | Màn đua, bảng ghi chép của Haru |
| 3 | Thăm dò và khai thác (ε-tham lam) | ε 0 · 0,1 · 0,3, mở phần thưởng thật, mục AI phán đoán (chỉ con đang nổi?) |
| 4 | Thưởng thêm (UCB) | Ba cách × 20 lần × 1.000 cuộc đua |
| 5 | Xem trạng thái rồi chọn (bandit ngữ cảnh) | Trung bình 15 trường hợp (slime × trạng thái) |
| Đối đầu | Chỉ Mallang · ε-tham lam · xem trạng thái | Cùng 1.000 cuộc đua, biểu đồ thu chi bánh quy |

Kiểm chứng (200 nghìn lượt đua): phần thưởng trung bình Malang 0,83 · Mongri 1,06 (duy nhất vượt 1) · với 1.000 lượt tìm được Mongri UCB 14/20, ε-tham lam 9/20, không khám phá 4/20 · cân bằng cookie xem trạng thái +202, chỉ Malang −157.

Không dùng tranh và nhân vật của game gốc (③④ KOEI 「Đại hàng hải 2」, ⑤ NC Soft 「Lineage」 slime và NPC): chỉ mô tả luật và khung (thay tiền bằng chip thực hành, bánh quy). Tranh là pixel art làm bằng Genspark (bìa, nền, sprite, cảnh kết quả, chuyển WebP bằng `build/import_art.py`), hướng dẫn tranh: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## Nội dung đã sửa
- v1.7 (2026-11-27): phản ánh pixel art ③·④·⑤ — thumbnail bìa và mục lục, bàn xúc xắc và hình xúc xắc, bàn bài blackjack, biểu cảm trợ lý AbaBot và mặt sau lá bài, đường đua slime (bố trí làn và vạch đích theo tranh), năm con slime (kèm hình nhảy), cảnh kết quả ba game (lớp phủ kết quả trong build/game.js). Chỉnh bố trí bàn trên màn hình điện thoại. Tranh quầy vé được giữ lại do vấn đề họa tiết lưới.
- v1.6 (2026-11-27): thêm ③ Xúc xắc Đại hàng hải 2 · ④ Blackjack Đại hàng hải 2 · ⑤ Đua slime (học tăng cường), mục lục 3 thẻ (mê cung là ⑥ đang chuẩn bị), hiệu ứng âm thanh (xúc xắc, lá bài, slime, xuất phát), build/game.js · game.css · kgcommon.py dùng chung, kiểm tra code/check_dice · blackjack · slime.js, 3 hướng dẫn tranh Genspark. Bìa tạm tự chuyển khi có tranh.
- v1.5 (2026-11-22): bản giải thích dễ (ai-lab-extend) — viết lại 6 hộp công thức của trợ lý trong ① và ② theo thứ tự 'nói bằng lời → xem bằng hình → thử bằng số → viết công thức (gấp)'. Số công thức hiện trực tiếp: ① 36→3 chỗ, ② 23→2 chỗ (không tính ghi kích thước bảng, code/formula_count.py). Đổi công thức tính trong bước 30 giây ôn tập và nặn bát thành lời. Số câu đố và số nút chỉ mục kiến thức không đổi.
- v1.4 (2026-11-21): thêm hiệu ứng âm thanh (build/sfx.js, tạo bằng Web Audio không cần file âm thanh) — ② tiếng đồng xu leng keng, tiếng suy nghĩ/hoảng của AbaBot, tiếng đồng xu trượt, tiếng thành công, kèn chiến thắng, tiếng thua thảm; ① tiếng đặt số, còi báo vi phạm luật, kèn hoàn thành, kết quả đua. Thêm nút bật/tắt âm thanh (được trình duyệt ghi nhớ).
- v1.3 (2026-11-21): ② Đã thêm pixel art trò chơi đồng xu — bìa, màn hình trò chơi Giữ lại 1 đồng xu (quán rượu bến cảng, AbaBot, khung hội thoại, chọn nhân vật Haru/Sia/Moa, cảnh kết quả), màn hình bàn Di chuyển đồng xu (đồng vàng và bạc trượt sang vị trí mới), ảnh thu nhỏ thẻ mục lục.
- v1.2 (2026-11-21): ① Đã cập nhật bìa pixel art Sudoku và hai cảnh (tạo bát, đua), thay ảnh thu nhỏ thẻ mục lục.
- v1.1 (2026-11-21): ② Đã thêm trò chơi đồng xu Đại hàng hải 4; mục lục ③ chuyển sang Mê cung (đang chuẩn bị); liên kết ② ở cuối phần ①. Đã tách kiểu khung giải thích chung sang build/page.css.
- v1.0 (2026-11-21): Mục lục loạt bài và công bố đầu tiên ① Sudoku.

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# AI bilan oʻynab oʻrganing seriyasi

Laboratoriya a’zolari Haru, Sia va Moa o‘yinchi sifatida o‘yinni o‘zlari yechadi, sun’iy intellekt xuddi shu o‘yinni qanday yechishini kuzatadi — laboratoriya sharhi seriyasi.

- Seriya mundarijasi: https://adminmrobo.github.io/ai_game_lab/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Qism | O‘yin | Mavzu | Sahifa |
|---|---|---|---|
| ① | Sudoku | Sun’iy intellekt sudokuni qanday yechadi? — Energiya modeli (idish yasash · to‘p dumalatish) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | Dengiz asri 4 tanga o‘yini | Sun’iy intellekt g‘alaba yo‘lini qanday topadi? — Orqadan hisoblash (o‘yin daraxti) · o‘zini o‘zi o‘ynab o‘rganish (Q-o‘rganish) · barcha yurishlarni topish (kenglik bo‘yicha qidirish) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | Dengiz asri 2 zar o‘yini | Sun’iy intellekt ehtimollikni qanday tanlaydi? — barcha holatlarni sanash (kombinatorika) · tashlab baholash (Monte-Karlo) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | Dengiz asri 2 blekjek | Sun’iy intellekt olish yoki to‘xtashni qanday hal qiladi? — dilerni hisoblash · qiymatlar jadvali (Bellman) · o‘ynab o‘rtacha olish (Monte-Karlo o‘rganish) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | Shilimshiq poygasi (Lineage shilimshiq poyga maydonidan moslashtirilgan) | Mustahkamlovchi o‘rganish noma’lum ehtimollikni qanday o‘rganadi? — izlash va foydalanish (ε-ochko‘z) · bonus berish (UCB) · holatga qarab tanlash (kontekstli bandit) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | Labirint | Tayyorlanmoqda | — |

## Til

Bu seriya asl koreys nusxasi va 6 ta tilda ko‘rinishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxati yoki pastki o‘ng burchakdagi 🌐 belgidan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreys sahifasiga birinchi marta kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi nusxaga o‘tiladi. Tarjima manzili orqali kirsangiz, o‘sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, shu tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Papka
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## Yig‘ish va tekshirish
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① Sudoku — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Sudoku qanday o‘yin | 4×4 mashq taxtasi, 9×9 oson va o‘rta |
| 2 | Jarimalarni sanash | Jarima ko‘zoynagi |
| 3 | Idish shaklida yasash | 2–6 bo‘sh joyli taxtaning barcha javoblarini jarima balandligida qurish |
| 4 | Nega "energiya" | To‘p qo‘yib ko‘ring |
| 5 | Idish yasash (o‘rganish) | Jarimalar jadvalini o‘rganish |
| 6 | To‘p dumalatish (xulosa) | Silkitishni sozlash, AI qaror burchagi |
| Poyga | Haru 0 · Sia 0,45 · Moa 0,9 | Bashorat, poyga, 10 martadan aylantirib ko‘rish |

Asosiy maqola: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

Tekshiruv (urug‘ qotirilgan 40 o‘yin): Haru 40 tasi kichik chuqurchada qoldi · Sia 40/40 muvaffaqiyat (o‘rtacha 959 qadam) · Moa 0/40

## ② Dengiz asri 4 tanga o‘yini — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Tanga o‘yinining ikki turi (1 tanga qoldirish · tanga ko‘chirish) | — |
| 2 | Ajdarbot va 1 tangani qoldirish | Boshlang‘ich sonini va birinchi yurishni tanlash, Haruning maslahati |
| 3 | Orqadan hisoblash (o‘yin daraxti) | 1–25 tanga g‘alaba/mag‘lubiyat jadvali, AI qaror burchagi (birinchi yurish doim foydalimi?) |
| 4 | O‘zini o‘ynab o‘rganish (Q-o‘rganish) | 1–1000 o‘yin ball jadvali, Ababot bilan 100 o‘yin |
| 5 | Tanga ko‘chirish — barcha yurishlarni topish (kenglik bo‘yicha qidirish) | Qo‘lda ko‘chirish, har yurishning joylashuvi, maqola tekshiruvi |
| Duel | Haru 10 o‘yin · Sia 100 o‘yin · Moa 1000 o‘yin bilan o‘rgatilgan AI va Ababot | Bashorat, duel |

Tekshiruv: yutqazadigan joylar 1, 5, 9, 13, 17, 21, 25 · Ababotga qarshi o‘rtacha g‘alaba (10 urug‘) 10 o‘yin 16 / 100 o‘yin 90 / 300 va undan ko‘p 100 · tanga ko‘chirish 10 xil joylashuv, eng qisqa 2 yurish · qidiruv xulosasidagi besh yurish yechimi 2-yurishda behuda, 4-yurishda oltin-oltin-oltin-kumush-kumush allaqachon.

Asl o‘yin rasmlari va qahramon rasmlari ishlatilmagan (faqat qoidalar tushuntirilgan). Piksel-art ko‘rsatma: `COVER_PROMPTS_ai_game_coin.md`

## ③ Dengiz asri 2 zar o‘yini — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Besh zarli poker (uch kishi, bir marta qayta tashlash), hadlar jadvali | — |
| 2 | Port stolidagi uch kishi | Ababot va chivinlar bilan o‘yin, Haruning maslahati (aniq g‘alaba ehtimoli) |
| 3 | Barcha holatlarni sanash | 7 776 ta holatni sanash, AI hukm burchagi (kombinatsiyalar qadri?) |
| 4 | Qayta tashlanadigan zarlarni tanlash (to‘liq sanash) | Har bir qoldirish holatining g‘alaba ehtimoli |
| 5 | Tashlab baholash (Monte-Karlo) | 10·100·1 000 marta tashlab, toʻgʻri chiziq bilan solishtirish |
| Duel | His · 30 marta · 300 marta · barcha holatlarni sanash | Bir xil 200 o‘yin, kutilgan g‘alaba foizi |

Tekshiruv (urugʻ belgilangan 1 500 oʻyin, kutilgan gʻalaba ulushi): sezgi 33,4% · 30 marta 33,2% · 300 marta 35,4% · hamma holatni sanash 35,7%. Birinchi tashlash kombinatsiyalari soni 6·150·300·240·1 200·1 800·3 600·480 (strit < fulhaus, yuqori juftlik < juftlik).

## ④ Dengiz asri 2 blekjek — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Faqat olish va to‘xtash bilan blekjek (diler 17da to‘xtaydi, cheksiz deck) | — |
| 2 | Diler AbaBot bilan bir oʻyin | Haruning maslahati (ikki kutilgan qiymat) |
| 3 | Dilerni hisoblash | Diler kartasiga qarab yakuniy natijalar taqsimoti |
| 4 | Qiymatlar jadvali (Bellman) | Olish/to‘xtash jadvali, AI qaror burchagi (16 bo‘lsa doim to‘xtashmi?) |
| 5 | O‘ynab o‘rtacha olish (Monte-Karlo o‘rganish, izlashni boshlash) | 1ming · 10ming · 100ming o‘yin o‘rganish, to‘g‘ri jadval bilan solishtirish |
| Duel | Dilerga taqlid · hech qachon ortiqcha ketmaslik · o‘rgangan jadval | Bir xil 20 000 o‘yin, yig‘ilgan chip grafigi |

Tekshiruv: diler 6 bo‘lganda ortiqcha ketish ehtimoli 42,3% · bir o‘yin o‘rtacha eng yaxshi jadval −2,42%, diler taqlidi −5,67%, ortiqcha ketmaslik −9,07% · 100 ming o‘yin o‘rgangan jadval to‘g‘ri javobi 192/200 (5 urug‘ o‘rtachasi).

## ⑤ Shilimshiq poygasi — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Laboratoriya shilimshiq poyga maydoni (5 shilimshiq, holat, belgilangan koeffitsiyent), ko‘p yo‘lli slot masalasi | — |
| 2 | Oʻzingiz qoʻllab-quvvatlang | Poyga ekrani, Haruning yozuv jadvali |
| 3 | Izlash va foydalanish (ε-ochko‘z) | ε 0 · 0,1 · 0,3, haqiqiy ulushni ochish, AI qaror burchagi (faqat mashhur shilimshiqmi?) |
| 4 | Bonus berish (UCB) | Uch usul × 20 marta × 1 000 poyga |
| 5 | Holatga qarab tanlash (kontekstli bandit) | (shilimshiq × holat) 15 xil o‘rtacha |
| Duel | Faqat Yumshoq · ε-ochko‘z · holatga qarab | Bir xil 1 000 poyga, kuki balansi grafigi |

Tekshiruv (200 000 poyga): qaytariladigan ulush Yumshoq 0,83 · Moʻngʻiloy 1,06 (yagona 1 dan katta) · 1 000 poyada Moʻngʻiloyni topish UCB 14/20, ε-ochgʻgʻ 9/20, tajribasiz 4/20 · kuki balansi holatni koʻrish +202, faqat Yumshoq −157.

Asl o‘yin rasmlari va qahramonlari (③④ KOEI «Dengiz asri 2», ⑤ NCsoft «Lineage» shilimshiqlari va NPClari) ishlatilmagan (faqat qoidalar va shakl tushuntirilgan, pul o‘rniga o‘quv chiplari va kukilar). Rasmlar Genspark bilan yaratilgan piksel-art (muqova, fon, sprite, natija sahnalari, `build/import_art.py` bilan WebP), rasm ko‘rsatmalari: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## Tuzatilgan joylar
- v1.7 (2026-11-27): ③·④·⑤ piksel-art joriy etildi — muqova va mundarija miniatyuralari, zar stoli va zar rasmlari, blekjek kartalar stoli, diler Ababot ifodasi va karta orqasi, shilimshiq poyga maydoni (rasmga mos yo‘laklar va finish chizig‘i), besh shilimshiq (sakrash rasmi bilan), uchala o‘yin natija sahnalari (build/game.js dagi natija qopqog‘i). Telefon ekranida stol joylashuvi tartibga keltirildi. Kassa rasmi to‘r naqshli muammo tufayli kechiktirildi.
- v1.6 (2026-11-27): ③ Dengiz asri 2 zar o‘yini · ④ Dengiz asri 2 blekjek · ⑤ Shilimshiq poygasi (kuchaytirilgan o‘rganish) qo‘shildi, mundarijada 3 karta (labirint ⑥ tayyorlanmoqda), ovoz effektlari (zar, karta, shilimshiq, start), umumiy build/game.js · game.css · kgcommon.py, tekshiruv code/check_dice · blackjack · slime.js, Genspark rasm ko‘rsatmalari 3 ta. Vaqtinchalik muqova rasm tayyor bo‘lganda avtomatik almashadi.
- v1.5 (2026-11-22): oson tushuntirish varianti (ai-lab-extend) — ①·② da yordamchi formula qutilari 6 ta qayta yozildi: 'so‘z bilan → rasmda ko‘rish → raqam bilan bir marta → formula bilan yozish (yig‘iladi)' tartibida. Ekranda ko‘rinadigan formulalar ①: 36→3 joy, ②: 23→2 joy (taxta o‘lchami yozuvi bundan mustasno, code/formula_count.py). 30 soniyalik takrorlash va idish bosqichidagi hisoblash formulalari so‘z bilan almashtirildi. Savollar soni va bilim indeksi tugunlari o‘zgarmadi.
- v1.4 (2026-11-21): ovoz effektlari qo‘shildi (build/sfx.js, audio fayl yo‘q, Web Audio bilan yaratilgan) — ② tanga jiringlashi, Ababot fikrlashi/xavotiri, tanga sirpanishi, muvaffaqiyat, g‘alaba fanfari, achchiq mag‘lubiyat; ① raqam qo‘yish, qoida buzilishi signali, to‘liq yechim fanfari, poyga natijasi. Ovozni yoqish/o‘chirish tugmasi (brauzerda eslab qolinadi).
- v1.3 (2026-11-21): ② Qirqqa o'yin piksel-san'ati qo'shildi — muqova, bitta tanga qoldirish o'yini ekrani (portdagi meyxona, AbaBot, muloqot oynasi, o'yinchi tanlash — Haru/Sia/Moa — va natija sahnasi), tangalarni ko'chirish stoli ekrani (oltin va kumush tangalar siljiydi), mundarija kartasi miniatyurasi.
- v1.2 (2026-11-21): ① Sudoku piksel-san'atli muqova va 2 ta sahna (idish yasash, poyga) qo'shildi; mundarija kartasi miniatyurasi almashtirildi.
- v1.1 (2026-11-21): ② Buyuk dengiz sayohati 4 tanga o'yini qo'shildi; mundarija ③ labirintga (tayyorlanmoqda) ko'chirildi; ① oxiriga ② ga havola qo'shildi. Umumiy izoh qutisi uslubi build/page.css ga ajratildi.
- v1.0 (2026-11-21): Seriya mundarijasi va ① Sudoku birinchi marta ochildi.

---

<a id="en"></a>

# AI Game Series

A lab commentary series where lab family members Haru, Sia, and Moa play the games themselves, and then follow how the AI plays the same games.

- Series table of contents: https://adminmrobo.github.io/ai_game_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Episode | Game | Topic | Page |
|---|---|---|---|
| ① | Sudoku | How does AI solve Sudoku? — energy models (building a bowl, rolling a ball) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | Age of Sail 4 coin game | How does AI find a winning strategy? — working backward (game tree), learning by self-play (Q-learning), finding all moves (breadth-first search) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | Age of Sail 2 Dice | How does AI choose with probability? — counting all cases (combinatorics), estimating by rolling (Monte Carlo) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | Age of Sail 2 Blackjack | How does AI decide whether to hit or stand? — working out the dealer, a value table (Bellman), trying and averaging (Monte Carlo learning) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | Slime Race (adapted from the Lineage slime racetrack) | How does reinforcement learning learn unknown probabilities? — exploring vs. using (ε-greedy), giving bonuses (UCB), choosing while seeing the state (contextual bandits) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | Maze | Coming soon | — |

## Language

This series is available in the Korean original and six translated versions.

- How to choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your chosen language is remembered by the browser.
- Automatic switching: on a first visit to the Korean page, if the browser language is supported it moves to that language version. Opening a translated address keeps it as is.
- Add `?lang=en` (for example) to the end of the address to open that language directly.
- Language files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Folder
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## Build and check
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① Sudoku — overview
| Step | Content | Try it yourself |
|---|---|---|
| 1 | What kind of game is Sudoku? | 4×4 practice board, 9×9 easy and normal |
| 2 | Counting penalties | Penalty magnifier |
| 3 | Building the bowl shape | Standing all answers of the 2–6 empty-cell board on the penalty height |
| 4 | Why "energy"? | Drop the ball |
| 5 | Building the bowl (learning) | Learning the penalty table |
| 6 | Rolling the ball (inference) | Shaking control, AI judgment corner |
| Race | Haru 0 · Sia 0.45 · Moa 0.9 | Predict, race, run 10 rounds each |

Source paper: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

Check run (40 rounds with fixed seed): Haru 40/40 stuck in a small dip · Sia 40/40 success (average 959 steps) · Moa 0/40

## ② Age of Sail 4 coin game — overview
| Step | Content | Try it yourself |
|---|---|---|
| 1 | Two coin games (leaving one coin, moving coins) | — |
| 2 | AbaBot and the 1-coin-left game | Choosing starting count and who goes first, Haru's tip |
| 3 | Working backward (game tree) | Win/lose table for 1–25 coins, AI judgment corner (does going first always win?) |
| 4 | Learning by playing itself (Q-learning) | Score table for 1–1000 rounds, 100 rounds vs. AbaBot |
| 5 | Moving coins — finding all moves (breadth-first search) | Moving directly, placement by move, strategy guide check |
| Showdown | AIs trained by Haru 10 rounds · Sia 100 rounds · Moa 1000 rounds vs. AbaBot | Predict, showdown |

Check: losing positions 1, 5, 9, 13, 17, 21, 25 · average wins vs. AbaBot (10 seeds) 10 rounds 16 / 100 rounds 90 / 300+ rounds 100 · 10 placements of moving coins, shortest 2 moves · the five-move solution in the search summary wastes a move at move 2 and is already gold-silver-gold-gold-gold by move 4.

The original game's art and character images were not used (only the rules are explained). Pixel-art prompt: `COVER_PROMPTS_ai_game_coin.md`

## ③ Daewohaehae 2 Dice — structure
| Step | Content | Try it yourself |
|---|---|---|
| 1 | Five-dice poker (three players, one re-roll), hand-ranking table | — |
| 2 | The three people at the table | Play against AbaBot and the Fruit Fly; Haru's tip (exact win probability) |
| 3 | Count all outcomes | Counting 7,776 outcomes, the AI judgment corner (is the hand ranking in order of rarity?) |
| 4 | Choosing which dice to re-roll (full enumeration) | Win probability for each keep choice in each situation |
| 5 | Estimate by rolling (Monte Carlo) | Rolling 10, 100, and 1,000 times each and comparing with the exact line |
| Showdown | Guess · 30 times · 300 times · count all outcomes | The same 200 games, expected win rate |

Check (fixed seed, 1,500 games, expected win rate): gut feeling 33.4% · 30 times 33.2% · 300 times 35.4% · counting every case 35.7%. First-roll hand category counts: 6·150·300·240·1,200·1,800·3,600·480 (straight < full house, no pair < one pair).

## ④ Daewohaehae 2 Blackjack — structure
| Step | Content | Try it yourself |
|---|---|---|
| 1 | Blackjack with only hit and stand (dealer stands on 17, infinite deck) | — |
| 2 | One hand against the dealer AbaBot | Haru's tip (two expected values) |
| 3 | Checking the dealer | Final-result distribution by dealer card |
| 4 | Expected-value table (Bellman) | Hit/stand table, AI verdict corner (always stand on 16?) |
| 5 | Play, then average (Monte Carlo learning, exploration starts) | Learn from 1,000, 10,000, and 100,000 games; compare with the answer table |
| Showdown | Imitating the dealer · never busting · the learned table | 20,000 hands of the same cards, cumulative-chip graph |

Check: busting chance when dealer shows 6 is 42.3% · best table average per hand −2.42%, dealer imitation −5.67%, never bust −9.07% · table learned from 100,000 games matches the answer in 192/200 (average over 5 seeds).

## ⑤ Slime Race — structure
| Step | Content | Try it yourself |
|---|---|---|
| 1 | Lab slime racetrack (5 slimes, status, fixed payouts), multi-armed bandit problem | — |
| 2 | Cheer yourself | Race screen, Haru's record sheet |
| 3 | Exploration and exploitation (ε-greedy) | ε 0 · 0.1 · 0.3, reveal true shares, AI verdict corner (only the popular slime?) |
| 4 | Bonus for uncertainty (UCB) | Three methods × 20 times × 1,000 runs |
| 5 | Choose by looking at the status (contextual bandit) | Average over 15 cases (slime × status) |
| Showdown | Only Malang · ε-greedy · status-aware | Cookie balance graph over the same 1,000 runs |

Check (200,000 runs): returned share Mallang 0.83 · Mongle 1.06 (the only one above 1) · found Mongle in 1,000 runs UCB 14/20, ε-greedy 9/20, no exploring 4/20 · cookie balance state-watching +202, Mallang only −157.

The original game's art and characters (③④ KOEI's 'Daewohaehae 2', ⑤ NCSOFT's 'Lineage' slimes and NPCs) were not used (only the rules and framework are explained, with practice chips and cookies instead of money). The art is pixel art made with Genspark (cover, backgrounds, sprites, result scenes, converted to WebP with `build/import_art.py`). Art prompts: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## Revision notes
- v1.7 (2026-11-27): ③④⑤ pixel art added — cover and contents thumbnails, dice table and dice art, blackjack card table, dealer AbaBot expressions, card backs, slime racetrack (lanes and finish line laid out to match the art), five slimes (including jumping frames), result scenes for the three games (result covers in build/game.js). Tidied the table layout for phone screens. The ticket-booth art is on hold due to a grid-pattern problem.
- v1.6 (2026-11-27): added ③ Daewohaehae 2 Dice · ④ Daewohaehae 2 Blackjack · ⑤ Slime Race (reinforcement learning), contents cards for 3 games (the maze is ⑥, in preparation), sound effects (dice, cards, slime, start), shared build/game.js · game.css · kgcommon.py, checks code/check_dice · blackjack · slime.js, three Genspark art prompts. Placeholder covers switch automatically when the art arrives.
- v1.5 (2026-11-22): plain-language edition (ai-lab-extend) — the six assistant formula boxes in ① and ② are rewritten in the order 'say it in words → see it as a picture → try the numbers → write the formula (collapsed)'. Formulas shown directly on screen: ① 36 → 3 places, ② 23 → 2 places (excluding the board-size notes, code/formula_count.py). The calculations in the 30-second review and bowl steps were turned into words. Quiz count and knowledge-index node count unchanged.
- v1.4 (2026-11-21): sound effects added (build/sfx.js, generated with Web Audio, no audio files) — ② coin clink, AbaBot thinking/panic, coin slide, success, victory fanfare, dramatic game over; ① number placement, rule-violation buzzer, completion fanfare, race results. Sound on/off button (remembered in the browser).
- v1.3 (2026-11-21): ② Added pixel art to the coin game — cover, the one-coin-left game screen (harbor tavern, AbaBot, dialogue box, choosing Haru/Sia/Moa as player, result scene), the coin-moving table screen (gold and silver coins sliding), and the index card thumbnail.
- v1.2 (2026-11-21): ① Added pixel-art Sudoku cover and two scenes (making a bowl, the race) and replaced the index card thumbnail.
- v1.1 (2026-11-21): ② Added the Age of Sail 4 coin game; moved ③ Maze (in preparation) in the index; added a ② link at the end of ①. Moved the shared commentary box style into build/page.css.
- v1.0 (2026-11-21): Series index and the first release of ① Sudoku.

---

<a id="zh"></a>

# 用 AI 玩游戏系列

这是一个实验室讲解系列：实验室成员 Haru、Sia、Moa 作为玩家亲自试玩游戏，并跟着看 AI 如何玩同一个游戏。

- 系列目录：https://adminmrobo.github.io/ai_game_lab/index.zh.html
- 作者：安尚善（(株)M-Robo CEO） · [作者介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 篇 | 游戏 | 主题 | 页面 |
|---|---|---|---|
| ① | 数独 | AI 是怎样解数独的？— 能量模型（造碗、滚球） | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | 大航海时代 4 硬币游戏 | AI 怎样找到必胜法？— 从后往前推（博弈树）、自己下棋学习（Q 学习）、找出所有走法（广度优先搜索） | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | 大航海时代 2 骰子 | AI 怎样用概率做选择？— 数完所有情况（组合数）、掷着估计（蒙特卡洛） | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | 大航海时代 2 二十一点 | AI 怎样决定要不要拿牌？— 看庄家、期望值表（贝尔曼）、玩过后取平均（蒙特卡洛学习） | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | 史莱姆赛跑（改编自天堂史莱姆赛场） | 强化学习怎样学习未知的概率？— 探索与利用（ε-贪心）、给奖励（UCB）、看状态再选（上下文赌博机） | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | 迷宫 | 筹备中 | — |

## 语言

本系列有韩文原版和 6 种外文版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是支持的语言，会切换到对应语言版。若通过译文网址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 文件夹
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## 构建与校验
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① 数独 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 数独是怎样的游戏 | 4×4 练习板，9×9 简单·普通 |
| 2 | 数罚分 | 罚分放大镜 |
| 3 | 做成碗的形状 | 把 2～6 个空格的所有答案按罚分高度排成碗 |
| 4 | 为什么叫“能量” | 放球试试 |
| 5 | 造碗（学习） | 学习罚分表 |
| 6 | 滚球（推理） | 调节摇晃，AI 判断角 |
| 赛跑 | Haru 0 · Sia 0.45 · Moa 0.9 | 预测、赛跑、各跑 10 局看看 |

基础论文：Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

校验（固定种子 40 局）：Haru 40 局全部困在小洼地 · Sia 40/40 成功（平均 959 步） · Moa 0/40

## ② 大航海时代 4 硬币游戏 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 两种硬币游戏（留下 1 枚硬币·移动硬币） | — |
| 2 | 算盘宝与留下 1 枚硬币 | 设定起始数量、选择先手，Haru 的提示 |
| 3 | 从后往前推（博弈树） | 1～25 枚的胜负表，AI 判断角（先手一定有利？） |
| 4 | 自己下棋学习（Q 学习） | 1～1000 局的得分表，与算盘宝下 100 局 |
| 5 | 移动硬币 — 找出所有走法（广度优先搜索） | 亲手移动、各走法的布局、攻略文章校验 |
| 对决 | 用 Haru 10 局·Sia 100 局·Moa 1000 局培养的 AI 对战算盘宝 | 预测、对决 |

校验：输的位置 1, 5, 9, 13, 17, 21, 25 · 与算盘宝对战的平均胜利（10 个种子）10 局 16 / 100 局 90 / 300 局以上 100 · 移动硬币布局 10 种，最短 2 步 · 搜索摘要中的五步解法中第 2 步是废棋，第 4 步已经是银银金金金。

没有使用原作游戏的画面和人物图（只说明规则）。像素画提示词：`COVER_PROMPTS_ai_game_coin.md`

## ③ 大航海时代 2 骰子 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 五颗骰子扑克（三位玩家，可重掷一次），牌型表 | — |
| 2 | 酒馆桌上的三个人 | 与算盘宝和果蝇对战，Haru 的提示（精确获胜概率） |
| 3 | 数完所有情况 | 数出7,776种，AI判断角（牌型按珍贵顺序？） |
| 4 | 选择重掷的骰子（完全枚举） | 各局面保留时的获胜概率 |
| 5 | 掷着估计（蒙特卡洛） | 各掷10·100·1,000次与正确线比较 |
| 对决 | 感觉 · 30 次 · 300 次 · 数完所有情况 | 同样 200 局，期望胜率 |

验算（固定种子1,500局，期望胜率）：凭感觉33.4% · 30次33.2% · 300次35.4% · 全部计数35.7%。首掷牌型情况数 6·150·300·240·1,200·1,800·3,600·480（顺子 < 葫芦，无对子 < 一对）。

## ④ 大航海时代 2 二十一点 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 只有要牌与停牌的二十一点（庄家 17 停牌，无限牌组） | — |
| 2 | 与庄家算盘宝玩一局 | Haru 的提示（两种期望值） |
| 3 | 看庄家 | 各庄家明牌下的最终结果分布 |
| 4 | 期望值表（贝尔曼） | 要牌·停牌表，AI 判断角（16 点一定停牌？） |
| 5 | 玩过后取平均（蒙特卡洛学习，开始探索） | 学习 1 千、1 万、10 万局，与正确答案表比较 |
| 对决 | 模仿庄家 · 绝不爆牌 · 学会的表 | 同样 2 万局，累计筹码图 |

校验：庄家明牌 6 时爆牌概率 42.3% · 每局平均最好的表 −2.42%，模仿庄家 −5.67%，绝不爆牌 −9.07% · 10 万局学习的表与正确答案一致 192/200（5 个种子平均）。

## ⑤ 史莱姆赛跑 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 研究室史莱姆赛场（5 只、状态、固定赔率），多臂老虎机问题 | — |
| 2 | 亲自加油 | 比赛画面，Haru 的记录表 |
| 3 | 探索与利用（ε-贪心） | ε 0·0.1·0.3，打开真实份额，AI 判断角（只选人气最高的？） |
| 4 | 给奖励（UCB） | 三种方法 × 20次 × 1,000场比赛 |
| 5 | 看状态再选（上下文赌博机） | （史莱姆 × 状态）15 种的平均 |
| 对决 | 只选 Mallang · ε-贪心 · 看状态选择 | 同一1,000场比赛，饼干收支图 |

验算（20万场比赛）：返还份额 软糖 0.83 · 萌萌 1.06（唯一超过1）· 1,000次找到萌萌 UCB 14/20，ε-贪心 9/20，无探索 4/20 · 饼干收支 看状态 +202，软糖只押 −157。

没有使用原作游戏的画面和人物（③④ KOEI《大航海时代 2》，⑤ NC SOFT《天堂》的史莱姆和 NPC）（只说明规则与框架，用练习筹码与饼干代替金钱）。画面是用 Genspark 制作的像素画（封面·背景·精灵·结果场景，通过 `build/import_art.py` 转换为 WebP），画面提示词：`COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## 修改内容
- v1.7（2026-11-27）：③·④·⑤ 加入像素画——封面与目录缩略图，骰子桌与骰子图，二十一点牌桌·庄家算盘宝表情·牌背，史莱姆赛场（按画面调整赛道和终点线位置）·五只史莱姆（含跳跃画面），三篇结果场景（build/game.js 的结果遮罩）。整理手机屏幕的桌面布局。售票处画面因网格图案问题暂缓。
- v1.6（2026-11-27）：新增 ③ 大航海时代 2 骰子 · ④ 大航海时代 2 二十一点 · ⑤ 史莱姆赛跑（强化学习），目录卡片增至 3 张（迷宫为 ⑥ 筹备中），音效（骰子、卡牌、史莱姆、起跑），公共 build/game.js·game.css·kgcommon.py，校验 code/check_dice·blackjack·slime.js，Genspark 画面提示词 3 份。临时封面在画面完成后自动切换。
- v1.5（2026-11-22）：简易讲解版（ai-lab-extend）——①·② 助手公式框 6 个改为“用话说 → 用图看 → 用数字试一次 → 用公式写（可折叠）”的顺序。屏幕上直接显示的公式 ① 36→3 处，② 23→2 处（不含棋盘大小标记，code/formula_count.py）。把 30 秒复习和碗的步骤中的计算式改为文字描述。测验题数和知识索引节点数不变。
- v1.4（2026-11-21）：加入音效（build/sfx.js，无需音频文件，用 Web Audio 生成）——② 硬币叮当、算盘宝思考/慌张、硬币滑动、成功、胜利号角，以及悲壮的游戏结束音；① 放置数字音、违规蜂鸣、完成号角、赛跑结果音。加入音效开/关按钮（记在浏览器中）。
- v1.3 (2026-11-21):② 硬币游戏像素画已加入——封面、一枚硬币留存游戏画面（港口酒馆、算盘宝、对话窗口、玩家哈鲁/西娅/茉雅选择、结果场景）、硬币移动桌面画面（金币、银币滑动移动），以及目录卡片缩略图。
- v1.2 (2026-11-21):① 数独像素画封面及场景两张（做碗、蕾丝）已加入，目录卡片缩略图已更换。
- v1.1 (2026-11-21):② 大航海时代4硬币游戏已加入；目录③迷宫（准备中）已移动；①整理结尾添加了②的链接。公共解说框样式已分离至 build/page.css。
- v1.0 (2026-11-21):系列目录及①数独首次公开。

---

<a id="ja"></a>

# AIで解くゲームシリーズ

研究室の仲間ハル・シア・モアがプレイヤーになってゲームを実際に解き、AIが同じゲームをどう解くかを追いかける研究室解説シリーズです。

- シリーズ目次: https://adminmrobo.github.io/ai_game_lab/index.ja.html
- 執筆: アン・サンソン (株式会社M-Robo 代表) · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 編 | ゲーム | 主題 | ページ |
|---|---|---|---|
| ① | スドク | AIはスドクをどう解くのか？ — エネルギーモデル(器づくり・ボール転がし) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | 大航海時代4 コインゲーム | AIは必勝法をどう見つけるのか？ — 後ろから考える(ゲーム木)・自分で打ちながら学ぶ(Q学習)・すべての手を探す(幅優先探索) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | 大航海時代2 ダイス | AIは確率でどう選ぶのか？ — すべての場合を数える(場合の数)・転がして見当をつける(モンテカルロ) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | 大航海時代2 ブラックジャック | AIはカードを引くか止めるかをどう決めるのか？ — ディーラーを見抜く・期待値表(ベルマン)・やってみて平均を取る(モンテカルロ学習) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | スライムレース(リネージュのスライム競争場をアレンジ) | 強化学習は知らない確率をどう学ぶのか？ — 探索と活用(ε-greedy)・おまけをあげる(UCB)・状態を見て選ぶ(文脈バンディット) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | 迷路 | 準備中 | — |

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合にその言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## フォルダ
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## ビルドと検算
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① スドク — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | スドクはどんなゲームか | 4×4の練習盤、9×9の易しい・普通 |
| 2 | ペナルティを数える | ペナルティの虫眼鏡 |
| 3 | 器の形にする | 空きマス2〜6個の盤のすべての答えを、ペナルティの高さで立てる |
| 4 | なぜ「エネルギー」なのか | ボールを置いてみる |
| 5 | 器づくり(学習) | ペナルティ表を学ぶ |
| 6 | ボール転がし(推論) | 揺らしの調整、AI判断コーナー |
| レース | ハル 0 · シア 0.45 · モア 0.9 | 予測、レース、10回ずつ回してみる |

元の論文: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

検算(種を固定した40回): ハル 40回すべて小さな窪みに閉じ込め · シア 40/40成功(平均959歩) · モア 0/40

## ② 大航海時代4 コインゲーム — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | コインゲーム2種類(コインを1枚残す・コインを動かす) | — |
| 2 | 主判ボットとコインを1枚残す | 開始枚数・先攻の選び方、ハルのヒント |
| 3 | 後ろから考える(ゲーム木) | 1〜25枚の勝敗表、AI判断コーナー(先攻は必ず有利?) |
| 4 | 自分で打ちながら学ぶ(Q学習) | 点数表1〜1000回、主判ボットと100回 |
| 5 | コインを動かす — すべての手を探す(幅優先探索) | 自分で動かす、手ごとの配置、攻略記事の検算 |
| 対決 | ハル10回 · シア100回 · モア1000回で育てたAI 対 主判ボット | 予測、対決 |

検算: 負ける位置 1, 5, 9, 13, 17, 21, 25 · 主判ボット相手の平均勝利(種10個) 10回16 / 100回90 / 300回以上100 · コインを動かす配置10通り、最短2手 · 検索要約の5手の解説は2手目が無駄手、4手目で既に銀銀金金金。

原作ゲームの絵・人物絵は使っていません(ルールのみ説明)。ピクセルアートの指示文: `COVER_PROMPTS_ai_game_coin.md`

## ③ 大航海時代2 ダイス — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | サイコロ5個のポーカー(3人、1回振り直し)、役の表 | — |
| 2 | 酒場のテーブルの3人 | 主判ボット・ショウジョウバエ研究員と対戦、ハルのヒント(正確な勝率) |
| 3 | すべての場合を数える | 7,776通りを数える、AI判断コーナー(役は貴重な順?) |
| 4 | 振り直すサイコロを選ぶ(完全列挙) | 場面ごとに残すたびの勝率 |
| 5 | 転がして見当をつける(モンテカルロ) | 10・100・1,000回ずつ転がし、正解の線と比べる |
| 対決 | 勘 · 30回 · 300回 · すべての場合を数える | 同じ200戦、期待勝率 |

検算(種を固定した1,500戦、期待勝率): 勘 33.4% · 30回 33.2% · 300回 35.4% · すべての場合を数える 35.7%。最初の振りの役の場合の数 6・150・300・240・1,200・1,800・3,600・480(ストレート < フルハウス、ノーペア < ワンペア)。

## ④ 大航海時代2 ブラックジャック — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | 引く・止めるだけのブラックジャック(ディーラーは17で止まる、無限デッキ) | — |
| 2 | ディーラーの主判ボットと1ゲーム | ハルのヒント(二つの期待値) |
| 3 | ディーラーを見抜く | ディーラーのカードごとの最終結果の分布 |
| 4 | 期待値表(ベルマン) | 引く・止める表、AI判断コーナー(16なら必ず止める?) |
| 5 | やってみて平均を取る(モンテカルロ学習、探索スタート) | 1千・1万・10万ゲームの学習、正解の表と比べる |
| 対決 | ディーラーのまね · 絶対にバーストしない · 覚えた表 | 同じカード2万ゲーム、累積チップのグラフ |

検算: ディーラー6のときバーストする確率 42.3% · 1ゲームあたりの平均が最も良い表 −2.42%、ディーラーのまね −5.67%、バーストしない −9.07% · 10万ゲーム学習の表の正解一致 192/200(種5個の平均)。

## ⑤ スライムレース — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | 研究室のスライム競争場(5匹、状態、固定オッズ)、多腕スロットマシンの問題 | — |
| 2 | 自分で応援する | レースの画面、ハルの記録表 |
| 3 | 探索と活用(ε-greedy) | ε 0・0.1・0.3、本当の取り分を開いてみる、AI判断コーナー(人気のスライムだけ?) |
| 4 | おまけをあげる(UCB) | 3つの方法 × 20回 × 1,000回のレース |
| 5 | 状態を見て選ぶ(文脈バンディット) | (スライム × 状態)15通りの平均 |
| 対決 | モンモンだけ · ε-greedy · 状態を見て | 同じ1,000回のレース、クッキーの収支グラフ |

検算(20万回のレース): 返ってくる取り分 モンモン 0.83 · モンゴ 1.06(唯一1を超える) · 1,000回でモンゴを見つけた率 UCB 14/20、ε-greedy 9/20、探索なし 4/20 · クッキーの収支 状態を見る +202、モンモンだけ −157。

原作ゲームの絵・人物(③④ KOEI『大航海時代2』、⑤ NCSOFT『リネージュ』のスライムとNPC)は使っていません(ルールや枠組みのみ説明、お金の代わりに練習チップ・クッキー)。絵はGensparkで作ったピクセルアート(表紙・背景・スプライト・結果の場面、`build/import_art.py`でWebP変換)、絵の指示文: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## 修正内容
- v1.7 (2026-11-27): ③・④・⑤ のピクセルアートを反映 — 表紙・目次サムネイル、ダイスのテーブルとサイコロの絵、ブラックジャックのカードのテーブル・ディーラー主判ボットの表情・カードの裏面、スライム競争場(絵に合わせてレーン・ゴールラインを配置)・スライム5匹(跳ねる絵を含む)、3編の結果の場面(build/game.jsの結果の覆い)。スマホ画面のテーブル配置を整理。窓口の絵は格子模様の問題で保留。
- v1.6 (2026-11-27): ③ 大航海時代2 ダイス · ④ 大航海時代2 ブラックジャック · ⑤ スライムレース(強化学習) を追加、目次カード3枚(迷路は⑥ 準備中)、効果音(サイコロ・カード・スライム・スタート)、共通の build/game.js · game.css · kgcommon.py、検算 code/check_dice・blackjack・slime.js、Gensparkの絵の指示文3種。仮の表紙は絵が来たら自動で切り替わる。
- v1.5 (2026-11-22): やさしい説明版(ai-lab-extend) — ①・② 助手の数式箱6つを「言葉で言うと → 図で見る → 数字で一度 → 式で書くと(折りたたみ)」の順に書き直し。画面にすぐ見える数式表示 ① 36→3か所、② 23→2か所(盤の大きさの表記を除く、code/formula_count.py)。30秒復習・器の段階の計算式を言葉に変えた。クイズ数・知識索引のノード数はそのまま。
- v1.4 (2026-11-21): 効果音を追加(build/sfx.js、音源ファイルなしでWeb Audioにより生成) — ② コインのチャリン・主判ボットの考え中/動揺・コインのすべり・成功・勝利のファンファーレ・無残なゲームオーバー、① 数字を置く音・ルール違反のブザー・完成のファンファーレ・レースの結果。効果音のオン/オフボタン(ブラウザに記憶)。
- v1.3 (2026-11-21): ② コインゲームのピクセルアート反映 — 表紙、1枚残しゲームの画面（港の酒場・アバボット・会話ウィンドウ・プレイヤーのハル／シア／モア選択・結果場面）、コイン移動テーブルの画面（金貨・銀貨がすべって移動）、目次カードのサムネイル。
- v1.2 (2026-11-21): ① 数独のピクセルアート表紙・場面2枚（器づくり、レース）を反映、目次カードのサムネイルを差し替え。
- v1.1 (2026-11-21): ② 大航海時代4のコインゲームを追加、目次 ③ 迷路（準備中）へ移動、① 整理の最後に ② へのリンク。共通の解説ボックスのスタイルを build/page.css に分離。
- v1.0 (2026-11-21): シリーズの目次と ① 数独の初公開。

---

<a id="uz"></a>

# AI bilan oʻynab oʻrganing seriyasi

Laboratoriya a’zolari Haru, Sia va Moa o‘yinchi sifatida o‘yinni o‘zlari yechadi, sun’iy intellekt xuddi shu o‘yinni qanday yechishini kuzatadi — laboratoriya sharhi seriyasi.

- Seriya mundarijasi: https://adminmrobo.github.io/ai_game_lab/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Qism | O‘yin | Mavzu | Sahifa |
|---|---|---|---|
| ① | Sudoku | Sun’iy intellekt sudokuni qanday yechadi? — Energiya modeli (idish yasash · to‘p dumalatish) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | Dengiz asri 4 tanga o‘yini | Sun’iy intellekt g‘alaba yo‘lini qanday topadi? — Orqadan hisoblash (o‘yin daraxti) · o‘zini o‘zi o‘ynab o‘rganish (Q-o‘rganish) · barcha yurishlarni topish (kenglik bo‘yicha qidirish) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | Dengiz asri 2 zar o‘yini | Sun’iy intellekt ehtimollikni qanday tanlaydi? — barcha holatlarni sanash (kombinatorika) · tashlab baholash (Monte-Karlo) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | Dengiz asri 2 blekjek | Sun’iy intellekt olish yoki to‘xtashni qanday hal qiladi? — dilerni hisoblash · qiymatlar jadvali (Bellman) · o‘ynab o‘rtacha olish (Monte-Karlo o‘rganish) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | Shilimshiq poygasi (Lineage shilimshiq poyga maydonidan moslashtirilgan) | Mustahkamlovchi o‘rganish noma’lum ehtimollikni qanday o‘rganadi? — izlash va foydalanish (ε-ochko‘z) · bonus berish (UCB) · holatga qarab tanlash (kontekstli bandit) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | Labirint | Tayyorlanmoqda | — |

## Til

Bu seriya asl koreys nusxasi va 6 ta tilda ko‘rinishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxati yoki pastki o‘ng burchakdagi 🌐 belgidan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreys sahifasiga birinchi marta kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi nusxaga o‘tiladi. Tarjima manzili orqali kirsangiz, o‘sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, shu tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Papka
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## Yig‘ish va tekshirish
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① Sudoku — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Sudoku qanday o‘yin | 4×4 mashq taxtasi, 9×9 oson va o‘rta |
| 2 | Jarimalarni sanash | Jarima ko‘zoynagi |
| 3 | Idish shaklida yasash | 2–6 bo‘sh joyli taxtaning barcha javoblarini jarima balandligida qurish |
| 4 | Nega "energiya" | To‘p qo‘yib ko‘ring |
| 5 | Idish yasash (o‘rganish) | Jarimalar jadvalini o‘rganish |
| 6 | To‘p dumalatish (xulosa) | Silkitishni sozlash, AI qaror burchagi |
| Poyga | Haru 0 · Sia 0,45 · Moa 0,9 | Bashorat, poyga, 10 martadan aylantirib ko‘rish |

Asosiy maqola: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

Tekshiruv (urug‘ qotirilgan 40 o‘yin): Haru 40 tasi kichik chuqurchada qoldi · Sia 40/40 muvaffaqiyat (o‘rtacha 959 qadam) · Moa 0/40

## ② Dengiz asri 4 tanga o‘yini — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Tanga o‘yinining ikki turi (1 tanga qoldirish · tanga ko‘chirish) | — |
| 2 | Ajdarbot va 1 tangani qoldirish | Boshlang‘ich sonini va birinchi yurishni tanlash, Haruning maslahati |
| 3 | Orqadan hisoblash (o‘yin daraxti) | 1–25 tanga g‘alaba/mag‘lubiyat jadvali, AI qaror burchagi (birinchi yurish doim foydalimi?) |
| 4 | O‘zini o‘ynab o‘rganish (Q-o‘rganish) | 1–1000 o‘yin ball jadvali, Ababot bilan 100 o‘yin |
| 5 | Tanga ko‘chirish — barcha yurishlarni topish (kenglik bo‘yicha qidirish) | Qo‘lda ko‘chirish, har yurishning joylashuvi, maqola tekshiruvi |
| Duel | Haru 10 o‘yin · Sia 100 o‘yin · Moa 1000 o‘yin bilan o‘rgatilgan AI va Ababot | Bashorat, duel |

Tekshiruv: yutqazadigan joylar 1, 5, 9, 13, 17, 21, 25 · Ababotga qarshi o‘rtacha g‘alaba (10 urug‘) 10 o‘yin 16 / 100 o‘yin 90 / 300 va undan ko‘p 100 · tanga ko‘chirish 10 xil joylashuv, eng qisqa 2 yurish · qidiruv xulosasidagi besh yurish yechimi 2-yurishda behuda, 4-yurishda oltin-oltin-oltin-kumush-kumush allaqachon.

Asl o‘yin rasmlari va qahramon rasmlari ishlatilmagan (faqat qoidalar tushuntirilgan). Piksel-art ko‘rsatma: `COVER_PROMPTS_ai_game_coin.md`

## ③ Dengiz asri 2 zar o‘yini — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Besh zarli poker (uch kishi, bir marta qayta tashlash), hadlar jadvali | — |
| 2 | Port stolidagi uch kishi | Ababot va chivinlar bilan o‘yin, Haruning maslahati (aniq g‘alaba ehtimoli) |
| 3 | Barcha holatlarni sanash | 7 776 ta holatni sanash, AI hukm burchagi (kombinatsiyalar qadri?) |
| 4 | Qayta tashlanadigan zarlarni tanlash (to‘liq sanash) | Har bir qoldirish holatining g‘alaba ehtimoli |
| 5 | Tashlab baholash (Monte-Karlo) | 10·100·1 000 marta tashlab, toʻgʻri chiziq bilan solishtirish |
| Duel | His · 30 marta · 300 marta · barcha holatlarni sanash | Bir xil 200 o‘yin, kutilgan g‘alaba foizi |

Tekshiruv (urugʻ belgilangan 1 500 oʻyin, kutilgan gʻalaba ulushi): sezgi 33,4% · 30 marta 33,2% · 300 marta 35,4% · hamma holatni sanash 35,7%. Birinchi tashlash kombinatsiyalari soni 6·150·300·240·1 200·1 800·3 600·480 (strit < fulhaus, yuqori juftlik < juftlik).

## ④ Dengiz asri 2 blekjek — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Faqat olish va to‘xtash bilan blekjek (diler 17da to‘xtaydi, cheksiz deck) | — |
| 2 | Diler AbaBot bilan bir oʻyin | Haruning maslahati (ikki kutilgan qiymat) |
| 3 | Dilerni hisoblash | Diler kartasiga qarab yakuniy natijalar taqsimoti |
| 4 | Qiymatlar jadvali (Bellman) | Olish/to‘xtash jadvali, AI qaror burchagi (16 bo‘lsa doim to‘xtashmi?) |
| 5 | O‘ynab o‘rtacha olish (Monte-Karlo o‘rganish, izlashni boshlash) | 1ming · 10ming · 100ming o‘yin o‘rganish, to‘g‘ri jadval bilan solishtirish |
| Duel | Dilerga taqlid · hech qachon ortiqcha ketmaslik · o‘rgangan jadval | Bir xil 20 000 o‘yin, yig‘ilgan chip grafigi |

Tekshiruv: diler 6 bo‘lganda ortiqcha ketish ehtimoli 42,3% · bir o‘yin o‘rtacha eng yaxshi jadval −2,42%, diler taqlidi −5,67%, ortiqcha ketmaslik −9,07% · 100 ming o‘yin o‘rgangan jadval to‘g‘ri javobi 192/200 (5 urug‘ o‘rtachasi).

## ⑤ Shilimshiq poygasi — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Laboratoriya shilimshiq poyga maydoni (5 shilimshiq, holat, belgilangan koeffitsiyent), ko‘p yo‘lli slot masalasi | — |
| 2 | Oʻzingiz qoʻllab-quvvatlang | Poyga ekrani, Haruning yozuv jadvali |
| 3 | Izlash va foydalanish (ε-ochko‘z) | ε 0 · 0,1 · 0,3, haqiqiy ulushni ochish, AI qaror burchagi (faqat mashhur shilimshiqmi?) |
| 4 | Bonus berish (UCB) | Uch usul × 20 marta × 1 000 poyga |
| 5 | Holatga qarab tanlash (kontekstli bandit) | (shilimshiq × holat) 15 xil o‘rtacha |
| Duel | Faqat Yumshoq · ε-ochko‘z · holatga qarab | Bir xil 1 000 poyga, kuki balansi grafigi |

Tekshiruv (200 000 poyga): qaytariladigan ulush Yumshoq 0,83 · Moʻngʻiloy 1,06 (yagona 1 dan katta) · 1 000 poyada Moʻngʻiloyni topish UCB 14/20, ε-ochgʻgʻ 9/20, tajribasiz 4/20 · kuki balansi holatni koʻrish +202, faqat Yumshoq −157.

Asl o‘yin rasmlari va qahramonlari (③④ KOEI «Dengiz asri 2», ⑤ NCsoft «Lineage» shilimshiqlari va NPClari) ishlatilmagan (faqat qoidalar va shakl tushuntirilgan, pul o‘rniga o‘quv chiplari va kukilar). Rasmlar Genspark bilan yaratilgan piksel-art (muqova, fon, sprite, natija sahnalari, `build/import_art.py` bilan WebP), rasm ko‘rsatmalari: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## Tuzatilgan joylar
- v1.7 (2026-11-27): ③·④·⑤ piksel-art joriy etildi — muqova va mundarija miniatyuralari, zar stoli va zar rasmlari, blekjek kartalar stoli, diler Ababot ifodasi va karta orqasi, shilimshiq poyga maydoni (rasmga mos yo‘laklar va finish chizig‘i), besh shilimshiq (sakrash rasmi bilan), uchala o‘yin natija sahnalari (build/game.js dagi natija qopqog‘i). Telefon ekranida stol joylashuvi tartibga keltirildi. Kassa rasmi to‘r naqshli muammo tufayli kechiktirildi.
- v1.6 (2026-11-27): ③ Dengiz asri 2 zar o‘yini · ④ Dengiz asri 2 blekjek · ⑤ Shilimshiq poygasi (kuchaytirilgan o‘rganish) qo‘shildi, mundarijada 3 karta (labirint ⑥ tayyorlanmoqda), ovoz effektlari (zar, karta, shilimshiq, start), umumiy build/game.js · game.css · kgcommon.py, tekshiruv code/check_dice · blackjack · slime.js, Genspark rasm ko‘rsatmalari 3 ta. Vaqtinchalik muqova rasm tayyor bo‘lganda avtomatik almashadi.
- v1.5 (2026-11-22): oson tushuntirish varianti (ai-lab-extend) — ①·② da yordamchi formula qutilari 6 ta qayta yozildi: 'so‘z bilan → rasmda ko‘rish → raqam bilan bir marta → formula bilan yozish (yig‘iladi)' tartibida. Ekranda ko‘rinadigan formulalar ①: 36→3 joy, ②: 23→2 joy (taxta o‘lchami yozuvi bundan mustasno, code/formula_count.py). 30 soniyalik takrorlash va idish bosqichidagi hisoblash formulalari so‘z bilan almashtirildi. Savollar soni va bilim indeksi tugunlari o‘zgarmadi.
- v1.4 (2026-11-21): ovoz effektlari qo‘shildi (build/sfx.js, audio fayl yo‘q, Web Audio bilan yaratilgan) — ② tanga jiringlashi, Ababot fikrlashi/xavotiri, tanga sirpanishi, muvaffaqiyat, g‘alaba fanfari, achchiq mag‘lubiyat; ① raqam qo‘yish, qoida buzilishi signali, to‘liq yechim fanfari, poyga natijasi. Ovozni yoqish/o‘chirish tugmasi (brauzerda eslab qolinadi).
- v1.3 (2026-11-21): ② Qirqqa o'yin piksel-san'ati qo'shildi — muqova, bitta tanga qoldirish o'yini ekrani (portdagi meyxona, AbaBot, muloqot oynasi, o'yinchi tanlash — Haru/Sia/Moa — va natija sahnasi), tangalarni ko'chirish stoli ekrani (oltin va kumush tangalar siljiydi), mundarija kartasi miniatyurasi.
- v1.2 (2026-11-21): ① Sudoku piksel-san'atli muqova va 2 ta sahna (idish yasash, poyga) qo'shildi; mundarija kartasi miniatyurasi almashtirildi.
- v1.1 (2026-11-21): ② Buyuk dengiz sayohati 4 tanga o'yini qo'shildi; mundarija ③ labirintga (tayyorlanmoqda) ko'chirildi; ① oxiriga ② ga havola qo'shildi. Umumiy izoh qutisi uslubi build/page.css ga ajratildi.
- v1.0 (2026-11-21): Seriya mundarijasi va ① Sudoku birinchi marta ochildi.

---

<a id="ru"></a>

# Серия «Игры с ИИ»

В этой серии научная лаборатория: Ха-ру, Сия и Моа играют в игры сами, а затем показываются, как ИИ играет в ту же игру.

- Оглавление серии: https://adminmrobo.github.io/ai_game_lab/index.ru.html
- Автор: Ан Сансун (генеральный директор M-Robo) · [о авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Выпуск | Игра | Тема | Страница |
|---|---|---|---|
| ① | Судоку | Как ИИ решает судоку? — модель энергии (лепка чаши · катание шарика) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | Монетная игра из «Пиратов Великой эпохи 4» | Как ИИ находит выигрышную стратегию? — рассуждение с конца (дерево игры) · обучение через самоигру (Q-обучение) · перебор всех ходов (поиск в ширину) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | Кости из «Пиратов Великой эпохи 2» | Как ИИ выбирает по вероятности? — подсчёт всех случаев · прикидка броском (Монте-Карло) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | Блэкджек из «Пиратов Великой эпохи 2» | Как ИИ решает, брать карту или нет? — анализ дилера · таблица ожидаемых значений (Беллман) · обучение на опыте (Монте-Карло) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | Гонка слаймов (адаптация трассы слаймов из «Lineage») | Как обучение с подкреплением учится неизвестным вероятностям? — исследование и использование (ε-жадность) · бонус за неизвестное (UCB) · выбор по состоянию (контекстный бандит) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | Лабиринт | В разработке | — |

## Язык

Эта серия доступна на корейском оригинале и на шести иностранных языках.

- Как выбрать: в меню наверху выберите язык в 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Адрес переводной версии открывается без перехода.
- Добавьте `?lang=en`, как в примере, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Папка
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## Сборка и проверка
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① Судоку — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Что такое судоку | Тренировочная доска 4×4, 9×9 лёгкая и обычная |
| 2 | Подсчёт штрафов | Лупа штрафов |
| 3 | Лепка чаши | Все ответы для досок с 2–6 пустыми ячейками — как высоты чаши |
| 4 | Почему «энергия» | Пусти шарик |
| 5 | Лепка чаши (обучение) | Учим таблицу штрафов |
| 6 | Катание шарика (вывод) | Настройка встряски, блок «ИИ решает» |
| Гонка | Ха-ру 0 · Сия 0.45 · Моа 0.9 | Прогноз, гонка, 10 раундов |

Основная статья: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

Проверка (фиксированный seed, 40 раундов): Ха-ру 40 из 40 застряли в маленькой яме · Сия 40/40 успех (в среднем 959 шагов) · Моа 0/40

## ② Монетная игра из «Пиратов Великой эпохи 4» — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Две монетные игры (оставить 1 монету · передвинуть монеты) | — |
| 2 | Джуфбот и монетная игра «оставь одну» | Выбор количества монет и первого хода, совет Ха-ру |
| 3 | Рассуждение с конца (дерево игры) | Таблица побед/поражений для 1–25 монет, блок «ИИ решает» (первый ход всегда выгоден?) |
| 4 | Обучение через самоигру (Q-обучение) | Таблица очков за 1–1000 партий, Джуфбот и 100 партий |
| 5 | Передвинуть монеты — перебор всех ходов (поиск в ширину) | Ручной ход, расстановка по ходам, проверка по статье |
| Поединок | ИИ, обученный Ха-ру (10 партий), Сией (100) и Моа (1000), против Джуфбота | Прогноз, поединок |

Проверка: проигрышные позиции 1, 5, 9, 13, 17, 21, 25 · средняя победа против Джуфбота (10 семян) 10 партий 16 / 100 партий 90 / 300 и более 100 · расстановка «передвинуть монеты», 10 вариантов, минимум 2 хода · в пятиходовом решении из поиска второй ход — пустой, и на четвёртом уже «ёёё».

Оригинальные игровые картинки и изображения персонажей не использовались (только описание правил). Промпт для пиксель-арта: `COVER_PROMPTS_ai_game_coin.md`

## ③ Кости из «Пиратов Великой эпохи 2» — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Покер с пятью костями (три игрока, одна переброска), таблица комбинаций | — |
| 2 | Три игрока за столом | Игра с Джуфботом и Ко-Ко, совет Ха-ру (точная вероятность) |
| 3 | Подсчёт всех случаев | Перебор 7 776 исходов, блок ИИ-решения (старшинство комбинаций?) |
| 4 | Выбор, какие кости перебросить (полный перебор) | Вероятность победы при каждом варианте оставить кости |
| 5 | Прикидка броском (Монте-Карло) | Бросаем по 10, 100, 1 000 раз и сравниваем с правильным ответом |
| Поединок | Чутьё · 30 раз · 300 раз · подсчёт всех случаев | 200 одинаковых партий, ожидаемый процент побед |

Проверка (фиксированное зерно, 1 500 партий, ожидаемый шанс): интуиция 33.4% · 30 раз 33.2% · 300 раз 35.4% · перебор всех 35.7%. Число исходов первого броска по комбинациям: 6·150·300·240·1 200·1 800·3 600·480 (стрит < фулл-хаус, старшая карта < одна пара).

## ④ Блэкджек из «Пиратов Великой эпохи 2» — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Блэкджек только с «взять» и «стоп» (дилер берёт до 17, колода бесконечная) | — |
| 2 | Партия с дилером Джуфботом | Совет Ха-ру (два ожидаемых значения) |
| 3 | Анализ дилера | Распределение итогов по карте дилера |
| 4 | Таблица ожидаемых значений (Беллман) | Таблица «взять/стоп», блок «ИИ решает» (при 16 всегда стоп?) |
| 5 | Обучение на опыте (Монте-Карло, начало исследования) | Обучение на 1 тыс., 10 тыс. и 100 тыс. раздачах, сравнение с эталонной таблицей |
| Поединок | Имитация дилера · никогда не перебор · выученная таблица | 20 000 одинаковых раздач, график накопленных фишек |

Проверка: при карте дилера 6 перебор 42.3% · средний лучший итог −2.42% за раздачу, имитация дилера −5.67%, без перебора −9.07% · таблица после 100 тыс. раздач совпадает с эталоном в 192/200 (среднее по 5 семенам).

## ⑤ Гонка слаймов — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Лаборатория слаймов (5 слаймов, состояния, фиксированные выплаты), задача с многоруким бандитом | — |
| 2 | Ставить самому | Экран гонки, журнал Ха-ру |
| 3 | Исследование и использование (ε-жадность) | ε 0 · 0.1 · 0.3, раскрытие настоящих долей, блок «ИИ решает» (только популярный слайм?) |
| 4 | Бонус за неизвестное (UCB) | Три способа × 20 раз × 1 000 гонок |
| 5 | Выбор по состоянию (контекстный бандит) | Среднее по 15 вариантам (слайм × состояние) |
| Поединок | Только «Мянгиги» · ε-жадность · по состоянию | Одни и те же 1 000 гонок, график печенек |

Проверка (200 000 гонок): возвращаемая доля Мялыш 0.83 · Комочек 1.06 (единственный больше 1) · найден Комочек за 1 000 гонок: UCB 14/20, ε-жадный 9/20, без исследования 4/20 · доход в печеньках: выбор по состоянию +202, только Мялыш −157.

Оригинальные игровые картинки и персонажи (③④ KOEI «Пираты Великой эпохи 2», ⑤ NCsoft «Lineage» — слаймы и NPC) не использовались (только правила и структура, деньги заменены тренировочными фишками и кукисами). Картинки — пиксель-арт, созданный в Genspark (обложки, фон, спрайты, сцены результатов; конверсия в WebP — `build/import_art.py`). Промпты: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## Исправления
- v1.7 (2026-11-27): пиксель-арт для ③ ④ ⑤ — обложки и миниатюры оглавления, стол и кости в «Костях», карточные столы, рубашки карт и мимика дилера-Джуфбота в блэкджеке, трасса слаймов (дорожки и финиш по картинке), пять слаймов (включая прыжковые кадры), сцены результатов трёх игр (обложки результатов в build/game.js). Исправлена раскладка столов на мобильном. Картинка кассы отложена из-за сетки.
- v1.6 (2026-11-27): добавлены ③ Кости «Пиратов Великой эпохи 2», ④ Блэкджек «Пиратов Великой эпохи 2», ⑤ Гонка слаймов (обучение с подкреплением); в оглавлении три карточки (лабиринт — ⑥ в разработке), звуки (кости, карты, слаймы, старт), общие build/game.js·game.css·kgcommon.py, проверки code/check_dice·blackjack·slime.js, три промпта для Genspark. Временная обложка заменится автоматически, когда появятся картинки.
- v1.5 (2026-11-22): облегчённая версия (ai-lab-extend) — шесть блоков формул ассистента в ① и ② переписаны в порядке «словами → картинкой → на числах → формулой (свёрнуто)». Формулы, видимые сразу на экране: ① 36→3, ② 23→2 (без обозначений размера доски, code/formula_count.py). Расчёты в 30-секундном повторении и на этапах чаши переписаны словами. Число тестов и узлов Указателя знаний не изменилось.
- v1.4 (2026-11-21): добавлены звуки (build/sfx.js, без звуковых файлов, через Web Audio) — ② звон монет, ИИ думает/растерян, скольжение монет, успех, фанфары победы, трагичный конец; ① звук установки числа, сигнал нарушения, фанфары при заполнении, результат гонки. Кнопка включения/выключения звука (запоминается в браузере).
- v1.3 (2026-11-21): ② Пиксельная графика игры с монетами — обложка, экран игры «Оставить 1 монету» (портовая таверна, АбаБот, окно диалога, выбор игроков Хару/Сия/Моа, сцена результата), экран стола «Перенос монет» (золотые и серебряные монеты скользят при перемещении), миниатюры карточек оглавления.
- v1.2 (2026-11-21): ① Пиксельная обложка судоку и две сцены (создание миски, гонки) обновлены, миниатюра карточки оглавления заменена.
- v1.1 (2026-11-21): ② Добавлена игра с монетами «Эпоха великих открытий 4», в оглавлении ③ Лабиринт (в разработке) перенесён, ① в конце раздела добавлена ссылка на ②. Стиль общих блоков пояснений вынесен в build/page.css.
- v1.0 (2026-11-21): Оглавление серии и первая публикация ① Судоку.

---

<a id="vi"></a>

# Loạt game với AI

Đây là loạt giải thích trong phòng thí nghiệm, nơi Haru, Sia và Moa, các thành viên trong phòng, trực tiếp chơi và theo dõi cách AI giải cùng game.

- Mục lục loạt: https://adminmrobo.github.io/ai_game_lab/index.vi.html
- Bài viết: Ahn Sangsun (Giám đốc (Công ty) M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Phần | Trò chơi | Chủ đề | Trang |
|---|---|---|---|
| ① | Sudoku | AI giải sudoku như thế nào? — Mô hình năng lượng (nặn bát · lăn bóng) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | Game đồng xu Đại hàng hải 4 | AI tìm nước thắng như thế nào? — Tính ngược từ cuối (cây trò chơi) · Tự chơi để học (học Q) · Tìm mọi nước (tìm theo chiều rộng) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | Xúc xắc Đại hàng hải 2 | AI chọn theo xác suất như thế nào? — Đếm mọi trường hợp (số trường hợp) · Gieo thử để ước lượng (Monte Carlo) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | Blackjack Đại hàng hải 2 | AI quyết định rút hay dừng như thế nào? — Suy từ phía nhà cái · Bảng kỳ vọng (Bellman) · Chơi rồi lấy trung bình (Monte Carlo học) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | Đua slime (phỏng theo trường đua slime Lineage) | Học tăng cường học xác suất chưa biết như thế nào? — Thăm dò và khai thác (ε-tham lam) · Thưởng thêm (UCB) · Xem trạng thái rồi chọn (bandit ngữ cảnh) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | Mê cung | Đang chuẩn bị | — |

## Ngôn ngữ

Loạt này có bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn từ hộp 🌐 Ngôn ngữ ở menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Khi vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` (ví dụ) vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Thư mục
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## Build và kiểm tra
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① Sudoku — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Sudoku là game thế nào | Bảng luyện 4×4, 9×9 dễ · vừa |
| 2 | Đếm phạt | Kính lúp phạt |
| 3 | Dựng hình bát | Vẽ chồng độ cao phạt của mọi đáp án các bảng có 2 đến 6 ô trống |
| 4 | Vì sao gọi là "năng lượng" | Thả bóng thử |
| 5 | Nặn bát (học) | Học bảng phạt |
| 6 | Lăn bóng (suy luận) | Điều chỉnh lắc, mục AI phán đoán |
| Cuộc đua | Haru 0 · Sia 0,45 · Moa 0,9 | Dự đoán, đua, quay 10 ván |

Bài báo gốc: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

Kiểm tra (hạt giống cố định 40 ván): Haru 40/40 ván đều kẹt trong hố nhỏ · Sia 40/40 thành công (trung bình 959 bước) · Moa 0/40

## ② Game đồng xu Đại hàng hải 4 — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Hai game đồng xu (giữ 1 đồng xu · chuyển đồng xu) | — |
| 2 | AbaBot và trò để lại 1 đồng | Chọn số lượng ban đầu và người đi trước, lời gợi ý của Haru |
| 3 | Tính ngược từ cuối (cây trò chơi) | Bảng thắng thua 1~25 đồng, mục AI phán đoán (người đi trước luôn có lợi?) |
| 4 | Tự chơi để học (Q-learning) | Bảng điểm 1~1000 ván, AbaBot và 100 ván |
| 5 | Chuyển đồng xu — tìm mọi nước (tìm theo chiều rộng) | Tự chuyển, bố trí theo nước, kiểm tra bài hướng dẫn |
| Đối đầu | AI được luyện 10 ván của Haru · 100 ván của Sia · 1000 ván của Moa đấu với AbaBot | Dự đoán, đối đầu |

Kiểm tính: ô thua 1, 5, 9, 13, 17, 21, 25 · thắng trung bình trước AbaBot (10 hạt giống) 10 ván 16 / 100 ván 90 / từ 300 ván trở lên 100 · 10 cách xếp trò dời đồng xu, ngắn nhất 2 nước · lời giải năm nước trong phần tóm tắt tìm kiếm: nước thứ 2 là nước thừa, đến nước thứ 4 đã ra bạc bạc vàng vàng vàng.

Không dùng tranh và nhân vật của game gốc (chỉ mô tả luật). Hướng dẫn pixel art: `COVER_PROMPTS_ai_game_coin.md`

## ③ Xúc xắc Đại hàng hải 2 — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Poker năm xúc xắc của ba người (được gieo lại một lần), bảng bộ | — |
| 2 | Ba người ngồi quanh bàn quán rượu | Đấu với AbaBot và ếch ruồi, lời gợi ý của Haru (xác suất thắng chính xác) |
| 3 | Đếm mọi trường hợp | Đếm 7.776 trường hợp, mục AI phán đoán (bộ bài có thứ tự quý như thế nào?) |
| 4 | Chọn xúc xắc để gieo lại (liệt kê đầy đủ) | Xác suất thắng khi giữ theo từng tình huống |
| 5 | Gieo thử để ước lượng (Monte Carlo) | Gieo 10, 100, 1.000 lần rồi so với đường đáp đúng |
| Đối đầu | Cảm · 30 lần · 300 lần · đếm mọi trường hợp | 200 ván giống nhau, tỉ lệ thắng kỳ vọng |

Kiểm tra (hạt giống cố định 1.500 ván, tỷ lệ thắng kỳ vọng): đoán 33,4% · 30 lần 33,2% · 300 lần 35,4% · đếm mọi trường hợp 35,7%. Số trường hợp của hạng bài tung đầu: 6·150·300·240·1.200·1.800·3.600·480 (sảnh < cù lũ, không đôi < một đôi).

## ④ Blackjack Đại hàng hải 2 — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Blackjack chỉ có rút và dừng (nhà cái dừng ở 17, bộ bài vô hạn) | — |
| 2 | Một ván với AbaBot làm nhà cái | Lời gợi ý của Haru (hai kỳ vọng) |
| 3 | Suy từ nhà cái | Phân bố kết quả cuối theo lá bài nhà cái |
| 4 | Bảng kỳ vọng (Bellman) | Bảng rút/dừng, mục AI phán đoán (16 thì luôn dừng?) |
| 5 | Chơi rồi lấy trung bình (Monte Carlo học, bắt đầu thăm dò) | Học 1 nghìn, 10 nghìn, 100 nghìn ván, so với bảng đáp đúng |
| Đối đầu | Bắt chước nhà cái · không bao giờ quá · bảng đã học | Cùng 20 nghìn ván bài, biểu đồ chip tích lũy |

Kiểm tra: khi nhà cái là 6 thì xác suất quá là 42,3% · trung bình mỗi ván bảng tốt nhất −2,42%, bắt chước nhà cái −5,67%, không quá −9,07% · học 100 nghìn ván, trùng đáp đúng 192/200 (trung bình 5 hạt giống).

## ⑤ Đua slime — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Đường đua slime của phòng (5 con, trạng thái, tỉ lệ cố định), bài toán máy đánh bạc nhiều khe | — |
| 2 | Cổ vũ trực tiếp | Màn đua, bảng ghi chép của Haru |
| 3 | Thăm dò và khai thác (ε-tham lam) | ε 0 · 0,1 · 0,3, mở phần thưởng thật, mục AI phán đoán (chỉ con đang nổi?) |
| 4 | Thưởng thêm (UCB) | Ba cách × 20 lần × 1.000 cuộc đua |
| 5 | Xem trạng thái rồi chọn (bandit ngữ cảnh) | Trung bình 15 trường hợp (slime × trạng thái) |
| Đối đầu | Chỉ Mallang · ε-tham lam · xem trạng thái | Cùng 1.000 cuộc đua, biểu đồ thu chi bánh quy |

Kiểm chứng (200 nghìn lượt đua): phần thưởng trung bình Malang 0,83 · Mongri 1,06 (duy nhất vượt 1) · với 1.000 lượt tìm được Mongri UCB 14/20, ε-tham lam 9/20, không khám phá 4/20 · cân bằng cookie xem trạng thái +202, chỉ Malang −157.

Không dùng tranh và nhân vật của game gốc (③④ KOEI 「Đại hàng hải 2」, ⑤ NC Soft 「Lineage」 slime và NPC): chỉ mô tả luật và khung (thay tiền bằng chip thực hành, bánh quy). Tranh là pixel art làm bằng Genspark (bìa, nền, sprite, cảnh kết quả, chuyển WebP bằng `build/import_art.py`), hướng dẫn tranh: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## Nội dung đã sửa
- v1.7 (2026-11-27): phản ánh pixel art ③·④·⑤ — thumbnail bìa và mục lục, bàn xúc xắc và hình xúc xắc, bàn bài blackjack, biểu cảm trợ lý AbaBot và mặt sau lá bài, đường đua slime (bố trí làn và vạch đích theo tranh), năm con slime (kèm hình nhảy), cảnh kết quả ba game (lớp phủ kết quả trong build/game.js). Chỉnh bố trí bàn trên màn hình điện thoại. Tranh quầy vé được giữ lại do vấn đề họa tiết lưới.
- v1.6 (2026-11-27): thêm ③ Xúc xắc Đại hàng hải 2 · ④ Blackjack Đại hàng hải 2 · ⑤ Đua slime (học tăng cường), mục lục 3 thẻ (mê cung là ⑥ đang chuẩn bị), hiệu ứng âm thanh (xúc xắc, lá bài, slime, xuất phát), build/game.js · game.css · kgcommon.py dùng chung, kiểm tra code/check_dice · blackjack · slime.js, 3 hướng dẫn tranh Genspark. Bìa tạm tự chuyển khi có tranh.
- v1.5 (2026-11-22): bản giải thích dễ (ai-lab-extend) — viết lại 6 hộp công thức của trợ lý trong ① và ② theo thứ tự 'nói bằng lời → xem bằng hình → thử bằng số → viết công thức (gấp)'. Số công thức hiện trực tiếp: ① 36→3 chỗ, ② 23→2 chỗ (không tính ghi kích thước bảng, code/formula_count.py). Đổi công thức tính trong bước 30 giây ôn tập và nặn bát thành lời. Số câu đố và số nút chỉ mục kiến thức không đổi.
- v1.4 (2026-11-21): thêm hiệu ứng âm thanh (build/sfx.js, tạo bằng Web Audio không cần file âm thanh) — ② tiếng đồng xu leng keng, tiếng suy nghĩ/hoảng của AbaBot, tiếng đồng xu trượt, tiếng thành công, kèn chiến thắng, tiếng thua thảm; ① tiếng đặt số, còi báo vi phạm luật, kèn hoàn thành, kết quả đua. Thêm nút bật/tắt âm thanh (được trình duyệt ghi nhớ).
- v1.3 (2026-11-21): ② Đã thêm pixel art trò chơi đồng xu — bìa, màn hình trò chơi Giữ lại 1 đồng xu (quán rượu bến cảng, AbaBot, khung hội thoại, chọn nhân vật Haru/Sia/Moa, cảnh kết quả), màn hình bàn Di chuyển đồng xu (đồng vàng và bạc trượt sang vị trí mới), ảnh thu nhỏ thẻ mục lục.
- v1.2 (2026-11-21): ① Đã cập nhật bìa pixel art Sudoku và hai cảnh (tạo bát, đua), thay ảnh thu nhỏ thẻ mục lục.
- v1.1 (2026-11-21): ② Đã thêm trò chơi đồng xu Đại hàng hải 4; mục lục ③ chuyển sang Mê cung (đang chuẩn bị); liên kết ② ở cuối phần ①. Đã tách kiểu khung giải thích chung sang build/page.css.
- v1.0 (2026-11-21): Mục lục loạt bài và công bố đầu tiên ① Sudoku.

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Серия «Игры с ИИ»

В этой серии научная лаборатория: Ха-ру, Сия и Моа играют в игры сами, а затем показываются, как ИИ играет в ту же игру.

- Оглавление серии: https://adminmrobo.github.io/ai_game_lab/index.ru.html
- Автор: Ан Сансун (генеральный директор M-Robo) · [о авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Выпуск | Игра | Тема | Страница |
|---|---|---|---|
| ① | Судоку | Как ИИ решает судоку? — модель энергии (лепка чаши · катание шарика) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | Монетная игра из «Пиратов Великой эпохи 4» | Как ИИ находит выигрышную стратегию? — рассуждение с конца (дерево игры) · обучение через самоигру (Q-обучение) · перебор всех ходов (поиск в ширину) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | Кости из «Пиратов Великой эпохи 2» | Как ИИ выбирает по вероятности? — подсчёт всех случаев · прикидка броском (Монте-Карло) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | Блэкджек из «Пиратов Великой эпохи 2» | Как ИИ решает, брать карту или нет? — анализ дилера · таблица ожидаемых значений (Беллман) · обучение на опыте (Монте-Карло) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | Гонка слаймов (адаптация трассы слаймов из «Lineage») | Как обучение с подкреплением учится неизвестным вероятностям? — исследование и использование (ε-жадность) · бонус за неизвестное (UCB) · выбор по состоянию (контекстный бандит) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | Лабиринт | В разработке | — |

## Язык

Эта серия доступна на корейском оригинале и на шести иностранных языках.

- Как выбрать: в меню наверху выберите язык в 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Адрес переводной версии открывается без перехода.
- Добавьте `?lang=en`, как в примере, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Папка
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## Сборка и проверка
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① Судоку — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Что такое судоку | Тренировочная доска 4×4, 9×9 лёгкая и обычная |
| 2 | Подсчёт штрафов | Лупа штрафов |
| 3 | Лепка чаши | Все ответы для досок с 2–6 пустыми ячейками — как высоты чаши |
| 4 | Почему «энергия» | Пусти шарик |
| 5 | Лепка чаши (обучение) | Учим таблицу штрафов |
| 6 | Катание шарика (вывод) | Настройка встряски, блок «ИИ решает» |
| Гонка | Ха-ру 0 · Сия 0.45 · Моа 0.9 | Прогноз, гонка, 10 раундов |

Основная статья: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

Проверка (фиксированный seed, 40 раундов): Ха-ру 40 из 40 застряли в маленькой яме · Сия 40/40 успех (в среднем 959 шагов) · Моа 0/40

## ② Монетная игра из «Пиратов Великой эпохи 4» — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Две монетные игры (оставить 1 монету · передвинуть монеты) | — |
| 2 | Джуфбот и монетная игра «оставь одну» | Выбор количества монет и первого хода, совет Ха-ру |
| 3 | Рассуждение с конца (дерево игры) | Таблица побед/поражений для 1–25 монет, блок «ИИ решает» (первый ход всегда выгоден?) |
| 4 | Обучение через самоигру (Q-обучение) | Таблица очков за 1–1000 партий, Джуфбот и 100 партий |
| 5 | Передвинуть монеты — перебор всех ходов (поиск в ширину) | Ручной ход, расстановка по ходам, проверка по статье |
| Поединок | ИИ, обученный Ха-ру (10 партий), Сией (100) и Моа (1000), против Джуфбота | Прогноз, поединок |

Проверка: проигрышные позиции 1, 5, 9, 13, 17, 21, 25 · средняя победа против Джуфбота (10 семян) 10 партий 16 / 100 партий 90 / 300 и более 100 · расстановка «передвинуть монеты», 10 вариантов, минимум 2 хода · в пятиходовом решении из поиска второй ход — пустой, и на четвёртом уже «ёёё».

Оригинальные игровые картинки и изображения персонажей не использовались (только описание правил). Промпт для пиксель-арта: `COVER_PROMPTS_ai_game_coin.md`

## ③ Кости из «Пиратов Великой эпохи 2» — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Покер с пятью костями (три игрока, одна переброска), таблица комбинаций | — |
| 2 | Три игрока за столом | Игра с Джуфботом и Ко-Ко, совет Ха-ру (точная вероятность) |
| 3 | Подсчёт всех случаев | Перебор 7 776 исходов, блок ИИ-решения (старшинство комбинаций?) |
| 4 | Выбор, какие кости перебросить (полный перебор) | Вероятность победы при каждом варианте оставить кости |
| 5 | Прикидка броском (Монте-Карло) | Бросаем по 10, 100, 1 000 раз и сравниваем с правильным ответом |
| Поединок | Чутьё · 30 раз · 300 раз · подсчёт всех случаев | 200 одинаковых партий, ожидаемый процент побед |

Проверка (фиксированное зерно, 1 500 партий, ожидаемый шанс): интуиция 33.4% · 30 раз 33.2% · 300 раз 35.4% · перебор всех 35.7%. Число исходов первого броска по комбинациям: 6·150·300·240·1 200·1 800·3 600·480 (стрит < фулл-хаус, старшая карта < одна пара).

## ④ Блэкджек из «Пиратов Великой эпохи 2» — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Блэкджек только с «взять» и «стоп» (дилер берёт до 17, колода бесконечная) | — |
| 2 | Партия с дилером Джуфботом | Совет Ха-ру (два ожидаемых значения) |
| 3 | Анализ дилера | Распределение итогов по карте дилера |
| 4 | Таблица ожидаемых значений (Беллман) | Таблица «взять/стоп», блок «ИИ решает» (при 16 всегда стоп?) |
| 5 | Обучение на опыте (Монте-Карло, начало исследования) | Обучение на 1 тыс., 10 тыс. и 100 тыс. раздачах, сравнение с эталонной таблицей |
| Поединок | Имитация дилера · никогда не перебор · выученная таблица | 20 000 одинаковых раздач, график накопленных фишек |

Проверка: при карте дилера 6 перебор 42.3% · средний лучший итог −2.42% за раздачу, имитация дилера −5.67%, без перебора −9.07% · таблица после 100 тыс. раздач совпадает с эталоном в 192/200 (среднее по 5 семенам).

## ⑤ Гонка слаймов — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Лаборатория слаймов (5 слаймов, состояния, фиксированные выплаты), задача с многоруким бандитом | — |
| 2 | Ставить самому | Экран гонки, журнал Ха-ру |
| 3 | Исследование и использование (ε-жадность) | ε 0 · 0.1 · 0.3, раскрытие настоящих долей, блок «ИИ решает» (только популярный слайм?) |
| 4 | Бонус за неизвестное (UCB) | Три способа × 20 раз × 1 000 гонок |
| 5 | Выбор по состоянию (контекстный бандит) | Среднее по 15 вариантам (слайм × состояние) |
| Поединок | Только «Мянгиги» · ε-жадность · по состоянию | Одни и те же 1 000 гонок, график печенек |

Проверка (200 000 гонок): возвращаемая доля Мялыш 0.83 · Комочек 1.06 (единственный больше 1) · найден Комочек за 1 000 гонок: UCB 14/20, ε-жадный 9/20, без исследования 4/20 · доход в печеньках: выбор по состоянию +202, только Мялыш −157.

Оригинальные игровые картинки и персонажи (③④ KOEI «Пираты Великой эпохи 2», ⑤ NCsoft «Lineage» — слаймы и NPC) не использовались (только правила и структура, деньги заменены тренировочными фишками и кукисами). Картинки — пиксель-арт, созданный в Genspark (обложки, фон, спрайты, сцены результатов; конверсия в WebP — `build/import_art.py`). Промпты: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## Исправления
- v1.7 (2026-11-27): пиксель-арт для ③ ④ ⑤ — обложки и миниатюры оглавления, стол и кости в «Костях», карточные столы, рубашки карт и мимика дилера-Джуфбота в блэкджеке, трасса слаймов (дорожки и финиш по картинке), пять слаймов (включая прыжковые кадры), сцены результатов трёх игр (обложки результатов в build/game.js). Исправлена раскладка столов на мобильном. Картинка кассы отложена из-за сетки.
- v1.6 (2026-11-27): добавлены ③ Кости «Пиратов Великой эпохи 2», ④ Блэкджек «Пиратов Великой эпохи 2», ⑤ Гонка слаймов (обучение с подкреплением); в оглавлении три карточки (лабиринт — ⑥ в разработке), звуки (кости, карты, слаймы, старт), общие build/game.js·game.css·kgcommon.py, проверки code/check_dice·blackjack·slime.js, три промпта для Genspark. Временная обложка заменится автоматически, когда появятся картинки.
- v1.5 (2026-11-22): облегчённая версия (ai-lab-extend) — шесть блоков формул ассистента в ① и ② переписаны в порядке «словами → картинкой → на числах → формулой (свёрнуто)». Формулы, видимые сразу на экране: ① 36→3, ② 23→2 (без обозначений размера доски, code/formula_count.py). Расчёты в 30-секундном повторении и на этапах чаши переписаны словами. Число тестов и узлов Указателя знаний не изменилось.
- v1.4 (2026-11-21): добавлены звуки (build/sfx.js, без звуковых файлов, через Web Audio) — ② звон монет, ИИ думает/растерян, скольжение монет, успех, фанфары победы, трагичный конец; ① звук установки числа, сигнал нарушения, фанфары при заполнении, результат гонки. Кнопка включения/выключения звука (запоминается в браузере).
- v1.3 (2026-11-21): ② Пиксельная графика игры с монетами — обложка, экран игры «Оставить 1 монету» (портовая таверна, АбаБот, окно диалога, выбор игроков Хару/Сия/Моа, сцена результата), экран стола «Перенос монет» (золотые и серебряные монеты скользят при перемещении), миниатюры карточек оглавления.
- v1.2 (2026-11-21): ① Пиксельная обложка судоку и две сцены (создание миски, гонки) обновлены, миниатюра карточки оглавления заменена.
- v1.1 (2026-11-21): ② Добавлена игра с монетами «Эпоха великих открытий 4», в оглавлении ③ Лабиринт (в разработке) перенесён, ① в конце раздела добавлена ссылка на ②. Стиль общих блоков пояснений вынесен в build/page.css.
- v1.0 (2026-11-21): Оглавление серии и первая публикация ① Судоку.

---

<a id="en"></a>

# AI Game Series

A lab commentary series where lab family members Haru, Sia, and Moa play the games themselves, and then follow how the AI plays the same games.

- Series table of contents: https://adminmrobo.github.io/ai_game_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Episode | Game | Topic | Page |
|---|---|---|---|
| ① | Sudoku | How does AI solve Sudoku? — energy models (building a bowl, rolling a ball) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | Age of Sail 4 coin game | How does AI find a winning strategy? — working backward (game tree), learning by self-play (Q-learning), finding all moves (breadth-first search) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | Age of Sail 2 Dice | How does AI choose with probability? — counting all cases (combinatorics), estimating by rolling (Monte Carlo) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | Age of Sail 2 Blackjack | How does AI decide whether to hit or stand? — working out the dealer, a value table (Bellman), trying and averaging (Monte Carlo learning) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | Slime Race (adapted from the Lineage slime racetrack) | How does reinforcement learning learn unknown probabilities? — exploring vs. using (ε-greedy), giving bonuses (UCB), choosing while seeing the state (contextual bandits) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | Maze | Coming soon | — |

## Language

This series is available in the Korean original and six translated versions.

- How to choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your chosen language is remembered by the browser.
- Automatic switching: on a first visit to the Korean page, if the browser language is supported it moves to that language version. Opening a translated address keeps it as is.
- Add `?lang=en` (for example) to the end of the address to open that language directly.
- Language files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Folder
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## Build and check
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① Sudoku — overview
| Step | Content | Try it yourself |
|---|---|---|
| 1 | What kind of game is Sudoku? | 4×4 practice board, 9×9 easy and normal |
| 2 | Counting penalties | Penalty magnifier |
| 3 | Building the bowl shape | Standing all answers of the 2–6 empty-cell board on the penalty height |
| 4 | Why "energy"? | Drop the ball |
| 5 | Building the bowl (learning) | Learning the penalty table |
| 6 | Rolling the ball (inference) | Shaking control, AI judgment corner |
| Race | Haru 0 · Sia 0.45 · Moa 0.9 | Predict, race, run 10 rounds each |

Source paper: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

Check run (40 rounds with fixed seed): Haru 40/40 stuck in a small dip · Sia 40/40 success (average 959 steps) · Moa 0/40

## ② Age of Sail 4 coin game — overview
| Step | Content | Try it yourself |
|---|---|---|
| 1 | Two coin games (leaving one coin, moving coins) | — |
| 2 | AbaBot and the 1-coin-left game | Choosing starting count and who goes first, Haru's tip |
| 3 | Working backward (game tree) | Win/lose table for 1–25 coins, AI judgment corner (does going first always win?) |
| 4 | Learning by playing itself (Q-learning) | Score table for 1–1000 rounds, 100 rounds vs. AbaBot |
| 5 | Moving coins — finding all moves (breadth-first search) | Moving directly, placement by move, strategy guide check |
| Showdown | AIs trained by Haru 10 rounds · Sia 100 rounds · Moa 1000 rounds vs. AbaBot | Predict, showdown |

Check: losing positions 1, 5, 9, 13, 17, 21, 25 · average wins vs. AbaBot (10 seeds) 10 rounds 16 / 100 rounds 90 / 300+ rounds 100 · 10 placements of moving coins, shortest 2 moves · the five-move solution in the search summary wastes a move at move 2 and is already gold-silver-gold-gold-gold by move 4.

The original game's art and character images were not used (only the rules are explained). Pixel-art prompt: `COVER_PROMPTS_ai_game_coin.md`

## ③ Daewohaehae 2 Dice — structure
| Step | Content | Try it yourself |
|---|---|---|
| 1 | Five-dice poker (three players, one re-roll), hand-ranking table | — |
| 2 | The three people at the table | Play against AbaBot and the Fruit Fly; Haru's tip (exact win probability) |
| 3 | Count all outcomes | Counting 7,776 outcomes, the AI judgment corner (is the hand ranking in order of rarity?) |
| 4 | Choosing which dice to re-roll (full enumeration) | Win probability for each keep choice in each situation |
| 5 | Estimate by rolling (Monte Carlo) | Rolling 10, 100, and 1,000 times each and comparing with the exact line |
| Showdown | Guess · 30 times · 300 times · count all outcomes | The same 200 games, expected win rate |

Check (fixed seed, 1,500 games, expected win rate): gut feeling 33.4% · 30 times 33.2% · 300 times 35.4% · counting every case 35.7%. First-roll hand category counts: 6·150·300·240·1,200·1,800·3,600·480 (straight < full house, no pair < one pair).

## ④ Daewohaehae 2 Blackjack — structure
| Step | Content | Try it yourself |
|---|---|---|
| 1 | Blackjack with only hit and stand (dealer stands on 17, infinite deck) | — |
| 2 | One hand against the dealer AbaBot | Haru's tip (two expected values) |
| 3 | Checking the dealer | Final-result distribution by dealer card |
| 4 | Expected-value table (Bellman) | Hit/stand table, AI verdict corner (always stand on 16?) |
| 5 | Play, then average (Monte Carlo learning, exploration starts) | Learn from 1,000, 10,000, and 100,000 games; compare with the answer table |
| Showdown | Imitating the dealer · never busting · the learned table | 20,000 hands of the same cards, cumulative-chip graph |

Check: busting chance when dealer shows 6 is 42.3% · best table average per hand −2.42%, dealer imitation −5.67%, never bust −9.07% · table learned from 100,000 games matches the answer in 192/200 (average over 5 seeds).

## ⑤ Slime Race — structure
| Step | Content | Try it yourself |
|---|---|---|
| 1 | Lab slime racetrack (5 slimes, status, fixed payouts), multi-armed bandit problem | — |
| 2 | Cheer yourself | Race screen, Haru's record sheet |
| 3 | Exploration and exploitation (ε-greedy) | ε 0 · 0.1 · 0.3, reveal true shares, AI verdict corner (only the popular slime?) |
| 4 | Bonus for uncertainty (UCB) | Three methods × 20 times × 1,000 runs |
| 5 | Choose by looking at the status (contextual bandit) | Average over 15 cases (slime × status) |
| Showdown | Only Malang · ε-greedy · status-aware | Cookie balance graph over the same 1,000 runs |

Check (200,000 runs): returned share Mallang 0.83 · Mongle 1.06 (the only one above 1) · found Mongle in 1,000 runs UCB 14/20, ε-greedy 9/20, no exploring 4/20 · cookie balance state-watching +202, Mallang only −157.

The original game's art and characters (③④ KOEI's 'Daewohaehae 2', ⑤ NCSOFT's 'Lineage' slimes and NPCs) were not used (only the rules and framework are explained, with practice chips and cookies instead of money). The art is pixel art made with Genspark (cover, backgrounds, sprites, result scenes, converted to WebP with `build/import_art.py`). Art prompts: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## Revision notes
- v1.7 (2026-11-27): ③④⑤ pixel art added — cover and contents thumbnails, dice table and dice art, blackjack card table, dealer AbaBot expressions, card backs, slime racetrack (lanes and finish line laid out to match the art), five slimes (including jumping frames), result scenes for the three games (result covers in build/game.js). Tidied the table layout for phone screens. The ticket-booth art is on hold due to a grid-pattern problem.
- v1.6 (2026-11-27): added ③ Daewohaehae 2 Dice · ④ Daewohaehae 2 Blackjack · ⑤ Slime Race (reinforcement learning), contents cards for 3 games (the maze is ⑥, in preparation), sound effects (dice, cards, slime, start), shared build/game.js · game.css · kgcommon.py, checks code/check_dice · blackjack · slime.js, three Genspark art prompts. Placeholder covers switch automatically when the art arrives.
- v1.5 (2026-11-22): plain-language edition (ai-lab-extend) — the six assistant formula boxes in ① and ② are rewritten in the order 'say it in words → see it as a picture → try the numbers → write the formula (collapsed)'. Formulas shown directly on screen: ① 36 → 3 places, ② 23 → 2 places (excluding the board-size notes, code/formula_count.py). The calculations in the 30-second review and bowl steps were turned into words. Quiz count and knowledge-index node count unchanged.
- v1.4 (2026-11-21): sound effects added (build/sfx.js, generated with Web Audio, no audio files) — ② coin clink, AbaBot thinking/panic, coin slide, success, victory fanfare, dramatic game over; ① number placement, rule-violation buzzer, completion fanfare, race results. Sound on/off button (remembered in the browser).
- v1.3 (2026-11-21): ② Added pixel art to the coin game — cover, the one-coin-left game screen (harbor tavern, AbaBot, dialogue box, choosing Haru/Sia/Moa as player, result scene), the coin-moving table screen (gold and silver coins sliding), and the index card thumbnail.
- v1.2 (2026-11-21): ① Added pixel-art Sudoku cover and two scenes (making a bowl, the race) and replaced the index card thumbnail.
- v1.1 (2026-11-21): ② Added the Age of Sail 4 coin game; moved ③ Maze (in preparation) in the index; added a ② link at the end of ①. Moved the shared commentary box style into build/page.css.
- v1.0 (2026-11-21): Series index and the first release of ① Sudoku.

---

<a id="zh"></a>

# 用 AI 玩游戏系列

这是一个实验室讲解系列：实验室成员 Haru、Sia、Moa 作为玩家亲自试玩游戏，并跟着看 AI 如何玩同一个游戏。

- 系列目录：https://adminmrobo.github.io/ai_game_lab/index.zh.html
- 作者：安尚善（(株)M-Robo CEO） · [作者介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 篇 | 游戏 | 主题 | 页面 |
|---|---|---|---|
| ① | 数独 | AI 是怎样解数独的？— 能量模型（造碗、滚球） | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | 大航海时代 4 硬币游戏 | AI 怎样找到必胜法？— 从后往前推（博弈树）、自己下棋学习（Q 学习）、找出所有走法（广度优先搜索） | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | 大航海时代 2 骰子 | AI 怎样用概率做选择？— 数完所有情况（组合数）、掷着估计（蒙特卡洛） | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | 大航海时代 2 二十一点 | AI 怎样决定要不要拿牌？— 看庄家、期望值表（贝尔曼）、玩过后取平均（蒙特卡洛学习） | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | 史莱姆赛跑（改编自天堂史莱姆赛场） | 强化学习怎样学习未知的概率？— 探索与利用（ε-贪心）、给奖励（UCB）、看状态再选（上下文赌博机） | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | 迷宫 | 筹备中 | — |

## 语言

本系列有韩文原版和 6 种外文版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是支持的语言，会切换到对应语言版。若通过译文网址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 文件夹
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## 构建与校验
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① 数独 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 数独是怎样的游戏 | 4×4 练习板，9×9 简单·普通 |
| 2 | 数罚分 | 罚分放大镜 |
| 3 | 做成碗的形状 | 把 2～6 个空格的所有答案按罚分高度排成碗 |
| 4 | 为什么叫“能量” | 放球试试 |
| 5 | 造碗（学习） | 学习罚分表 |
| 6 | 滚球（推理） | 调节摇晃，AI 判断角 |
| 赛跑 | Haru 0 · Sia 0.45 · Moa 0.9 | 预测、赛跑、各跑 10 局看看 |

基础论文：Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

校验（固定种子 40 局）：Haru 40 局全部困在小洼地 · Sia 40/40 成功（平均 959 步） · Moa 0/40

## ② 大航海时代 4 硬币游戏 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 两种硬币游戏（留下 1 枚硬币·移动硬币） | — |
| 2 | 算盘宝与留下 1 枚硬币 | 设定起始数量、选择先手，Haru 的提示 |
| 3 | 从后往前推（博弈树） | 1～25 枚的胜负表，AI 判断角（先手一定有利？） |
| 4 | 自己下棋学习（Q 学习） | 1～1000 局的得分表，与算盘宝下 100 局 |
| 5 | 移动硬币 — 找出所有走法（广度优先搜索） | 亲手移动、各走法的布局、攻略文章校验 |
| 对决 | 用 Haru 10 局·Sia 100 局·Moa 1000 局培养的 AI 对战算盘宝 | 预测、对决 |

校验：输的位置 1, 5, 9, 13, 17, 21, 25 · 与算盘宝对战的平均胜利（10 个种子）10 局 16 / 100 局 90 / 300 局以上 100 · 移动硬币布局 10 种，最短 2 步 · 搜索摘要中的五步解法中第 2 步是废棋，第 4 步已经是银银金金金。

没有使用原作游戏的画面和人物图（只说明规则）。像素画提示词：`COVER_PROMPTS_ai_game_coin.md`

## ③ 大航海时代 2 骰子 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 五颗骰子扑克（三位玩家，可重掷一次），牌型表 | — |
| 2 | 酒馆桌上的三个人 | 与算盘宝和果蝇对战，Haru 的提示（精确获胜概率） |
| 3 | 数完所有情况 | 数出7,776种，AI判断角（牌型按珍贵顺序？） |
| 4 | 选择重掷的骰子（完全枚举） | 各局面保留时的获胜概率 |
| 5 | 掷着估计（蒙特卡洛） | 各掷10·100·1,000次与正确线比较 |
| 对决 | 感觉 · 30 次 · 300 次 · 数完所有情况 | 同样 200 局，期望胜率 |

验算（固定种子1,500局，期望胜率）：凭感觉33.4% · 30次33.2% · 300次35.4% · 全部计数35.7%。首掷牌型情况数 6·150·300·240·1,200·1,800·3,600·480（顺子 < 葫芦，无对子 < 一对）。

## ④ 大航海时代 2 二十一点 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 只有要牌与停牌的二十一点（庄家 17 停牌，无限牌组） | — |
| 2 | 与庄家算盘宝玩一局 | Haru 的提示（两种期望值） |
| 3 | 看庄家 | 各庄家明牌下的最终结果分布 |
| 4 | 期望值表（贝尔曼） | 要牌·停牌表，AI 判断角（16 点一定停牌？） |
| 5 | 玩过后取平均（蒙特卡洛学习，开始探索） | 学习 1 千、1 万、10 万局，与正确答案表比较 |
| 对决 | 模仿庄家 · 绝不爆牌 · 学会的表 | 同样 2 万局，累计筹码图 |

校验：庄家明牌 6 时爆牌概率 42.3% · 每局平均最好的表 −2.42%，模仿庄家 −5.67%，绝不爆牌 −9.07% · 10 万局学习的表与正确答案一致 192/200（5 个种子平均）。

## ⑤ 史莱姆赛跑 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 研究室史莱姆赛场（5 只、状态、固定赔率），多臂老虎机问题 | — |
| 2 | 亲自加油 | 比赛画面，Haru 的记录表 |
| 3 | 探索与利用（ε-贪心） | ε 0·0.1·0.3，打开真实份额，AI 判断角（只选人气最高的？） |
| 4 | 给奖励（UCB） | 三种方法 × 20次 × 1,000场比赛 |
| 5 | 看状态再选（上下文赌博机） | （史莱姆 × 状态）15 种的平均 |
| 对决 | 只选 Mallang · ε-贪心 · 看状态选择 | 同一1,000场比赛，饼干收支图 |

验算（20万场比赛）：返还份额 软糖 0.83 · 萌萌 1.06（唯一超过1）· 1,000次找到萌萌 UCB 14/20，ε-贪心 9/20，无探索 4/20 · 饼干收支 看状态 +202，软糖只押 −157。

没有使用原作游戏的画面和人物（③④ KOEI《大航海时代 2》，⑤ NC SOFT《天堂》的史莱姆和 NPC）（只说明规则与框架，用练习筹码与饼干代替金钱）。画面是用 Genspark 制作的像素画（封面·背景·精灵·结果场景，通过 `build/import_art.py` 转换为 WebP），画面提示词：`COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## 修改内容
- v1.7（2026-11-27）：③·④·⑤ 加入像素画——封面与目录缩略图，骰子桌与骰子图，二十一点牌桌·庄家算盘宝表情·牌背，史莱姆赛场（按画面调整赛道和终点线位置）·五只史莱姆（含跳跃画面），三篇结果场景（build/game.js 的结果遮罩）。整理手机屏幕的桌面布局。售票处画面因网格图案问题暂缓。
- v1.6（2026-11-27）：新增 ③ 大航海时代 2 骰子 · ④ 大航海时代 2 二十一点 · ⑤ 史莱姆赛跑（强化学习），目录卡片增至 3 张（迷宫为 ⑥ 筹备中），音效（骰子、卡牌、史莱姆、起跑），公共 build/game.js·game.css·kgcommon.py，校验 code/check_dice·blackjack·slime.js，Genspark 画面提示词 3 份。临时封面在画面完成后自动切换。
- v1.5（2026-11-22）：简易讲解版（ai-lab-extend）——①·② 助手公式框 6 个改为“用话说 → 用图看 → 用数字试一次 → 用公式写（可折叠）”的顺序。屏幕上直接显示的公式 ① 36→3 处，② 23→2 处（不含棋盘大小标记，code/formula_count.py）。把 30 秒复习和碗的步骤中的计算式改为文字描述。测验题数和知识索引节点数不变。
- v1.4（2026-11-21）：加入音效（build/sfx.js，无需音频文件，用 Web Audio 生成）——② 硬币叮当、算盘宝思考/慌张、硬币滑动、成功、胜利号角，以及悲壮的游戏结束音；① 放置数字音、违规蜂鸣、完成号角、赛跑结果音。加入音效开/关按钮（记在浏览器中）。
- v1.3 (2026-11-21):② 硬币游戏像素画已加入——封面、一枚硬币留存游戏画面（港口酒馆、算盘宝、对话窗口、玩家哈鲁/西娅/茉雅选择、结果场景）、硬币移动桌面画面（金币、银币滑动移动），以及目录卡片缩略图。
- v1.2 (2026-11-21):① 数独像素画封面及场景两张（做碗、蕾丝）已加入，目录卡片缩略图已更换。
- v1.1 (2026-11-21):② 大航海时代4硬币游戏已加入；目录③迷宫（准备中）已移动；①整理结尾添加了②的链接。公共解说框样式已分离至 build/page.css。
- v1.0 (2026-11-21):系列目录及①数独首次公开。

---

<a id="ja"></a>

# AIで解くゲームシリーズ

研究室の仲間ハル・シア・モアがプレイヤーになってゲームを実際に解き、AIが同じゲームをどう解くかを追いかける研究室解説シリーズです。

- シリーズ目次: https://adminmrobo.github.io/ai_game_lab/index.ja.html
- 執筆: アン・サンソン (株式会社M-Robo 代表) · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 編 | ゲーム | 主題 | ページ |
|---|---|---|---|
| ① | スドク | AIはスドクをどう解くのか？ — エネルギーモデル(器づくり・ボール転がし) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | 大航海時代4 コインゲーム | AIは必勝法をどう見つけるのか？ — 後ろから考える(ゲーム木)・自分で打ちながら学ぶ(Q学習)・すべての手を探す(幅優先探索) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | 大航海時代2 ダイス | AIは確率でどう選ぶのか？ — すべての場合を数える(場合の数)・転がして見当をつける(モンテカルロ) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | 大航海時代2 ブラックジャック | AIはカードを引くか止めるかをどう決めるのか？ — ディーラーを見抜く・期待値表(ベルマン)・やってみて平均を取る(モンテカルロ学習) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | スライムレース(リネージュのスライム競争場をアレンジ) | 強化学習は知らない確率をどう学ぶのか？ — 探索と活用(ε-greedy)・おまけをあげる(UCB)・状態を見て選ぶ(文脈バンディット) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | 迷路 | 準備中 | — |

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合にその言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## フォルダ
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## ビルドと検算
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① スドク — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | スドクはどんなゲームか | 4×4の練習盤、9×9の易しい・普通 |
| 2 | ペナルティを数える | ペナルティの虫眼鏡 |
| 3 | 器の形にする | 空きマス2〜6個の盤のすべての答えを、ペナルティの高さで立てる |
| 4 | なぜ「エネルギー」なのか | ボールを置いてみる |
| 5 | 器づくり(学習) | ペナルティ表を学ぶ |
| 6 | ボール転がし(推論) | 揺らしの調整、AI判断コーナー |
| レース | ハル 0 · シア 0.45 · モア 0.9 | 予測、レース、10回ずつ回してみる |

元の論文: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

検算(種を固定した40回): ハル 40回すべて小さな窪みに閉じ込め · シア 40/40成功(平均959歩) · モア 0/40

## ② 大航海時代4 コインゲーム — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | コインゲーム2種類(コインを1枚残す・コインを動かす) | — |
| 2 | 主判ボットとコインを1枚残す | 開始枚数・先攻の選び方、ハルのヒント |
| 3 | 後ろから考える(ゲーム木) | 1〜25枚の勝敗表、AI判断コーナー(先攻は必ず有利?) |
| 4 | 自分で打ちながら学ぶ(Q学習) | 点数表1〜1000回、主判ボットと100回 |
| 5 | コインを動かす — すべての手を探す(幅優先探索) | 自分で動かす、手ごとの配置、攻略記事の検算 |
| 対決 | ハル10回 · シア100回 · モア1000回で育てたAI 対 主判ボット | 予測、対決 |

検算: 負ける位置 1, 5, 9, 13, 17, 21, 25 · 主判ボット相手の平均勝利(種10個) 10回16 / 100回90 / 300回以上100 · コインを動かす配置10通り、最短2手 · 検索要約の5手の解説は2手目が無駄手、4手目で既に銀銀金金金。

原作ゲームの絵・人物絵は使っていません(ルールのみ説明)。ピクセルアートの指示文: `COVER_PROMPTS_ai_game_coin.md`

## ③ 大航海時代2 ダイス — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | サイコロ5個のポーカー(3人、1回振り直し)、役の表 | — |
| 2 | 酒場のテーブルの3人 | 主判ボット・ショウジョウバエ研究員と対戦、ハルのヒント(正確な勝率) |
| 3 | すべての場合を数える | 7,776通りを数える、AI判断コーナー(役は貴重な順?) |
| 4 | 振り直すサイコロを選ぶ(完全列挙) | 場面ごとに残すたびの勝率 |
| 5 | 転がして見当をつける(モンテカルロ) | 10・100・1,000回ずつ転がし、正解の線と比べる |
| 対決 | 勘 · 30回 · 300回 · すべての場合を数える | 同じ200戦、期待勝率 |

検算(種を固定した1,500戦、期待勝率): 勘 33.4% · 30回 33.2% · 300回 35.4% · すべての場合を数える 35.7%。最初の振りの役の場合の数 6・150・300・240・1,200・1,800・3,600・480(ストレート < フルハウス、ノーペア < ワンペア)。

## ④ 大航海時代2 ブラックジャック — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | 引く・止めるだけのブラックジャック(ディーラーは17で止まる、無限デッキ) | — |
| 2 | ディーラーの主判ボットと1ゲーム | ハルのヒント(二つの期待値) |
| 3 | ディーラーを見抜く | ディーラーのカードごとの最終結果の分布 |
| 4 | 期待値表(ベルマン) | 引く・止める表、AI判断コーナー(16なら必ず止める?) |
| 5 | やってみて平均を取る(モンテカルロ学習、探索スタート) | 1千・1万・10万ゲームの学習、正解の表と比べる |
| 対決 | ディーラーのまね · 絶対にバーストしない · 覚えた表 | 同じカード2万ゲーム、累積チップのグラフ |

検算: ディーラー6のときバーストする確率 42.3% · 1ゲームあたりの平均が最も良い表 −2.42%、ディーラーのまね −5.67%、バーストしない −9.07% · 10万ゲーム学習の表の正解一致 192/200(種5個の平均)。

## ⑤ スライムレース — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | 研究室のスライム競争場(5匹、状態、固定オッズ)、多腕スロットマシンの問題 | — |
| 2 | 自分で応援する | レースの画面、ハルの記録表 |
| 3 | 探索と活用(ε-greedy) | ε 0・0.1・0.3、本当の取り分を開いてみる、AI判断コーナー(人気のスライムだけ?) |
| 4 | おまけをあげる(UCB) | 3つの方法 × 20回 × 1,000回のレース |
| 5 | 状態を見て選ぶ(文脈バンディット) | (スライム × 状態)15通りの平均 |
| 対決 | モンモンだけ · ε-greedy · 状態を見て | 同じ1,000回のレース、クッキーの収支グラフ |

検算(20万回のレース): 返ってくる取り分 モンモン 0.83 · モンゴ 1.06(唯一1を超える) · 1,000回でモンゴを見つけた率 UCB 14/20、ε-greedy 9/20、探索なし 4/20 · クッキーの収支 状態を見る +202、モンモンだけ −157。

原作ゲームの絵・人物(③④ KOEI『大航海時代2』、⑤ NCSOFT『リネージュ』のスライムとNPC)は使っていません(ルールや枠組みのみ説明、お金の代わりに練習チップ・クッキー)。絵はGensparkで作ったピクセルアート(表紙・背景・スプライト・結果の場面、`build/import_art.py`でWebP変換)、絵の指示文: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## 修正内容
- v1.7 (2026-11-27): ③・④・⑤ のピクセルアートを反映 — 表紙・目次サムネイル、ダイスのテーブルとサイコロの絵、ブラックジャックのカードのテーブル・ディーラー主判ボットの表情・カードの裏面、スライム競争場(絵に合わせてレーン・ゴールラインを配置)・スライム5匹(跳ねる絵を含む)、3編の結果の場面(build/game.jsの結果の覆い)。スマホ画面のテーブル配置を整理。窓口の絵は格子模様の問題で保留。
- v1.6 (2026-11-27): ③ 大航海時代2 ダイス · ④ 大航海時代2 ブラックジャック · ⑤ スライムレース(強化学習) を追加、目次カード3枚(迷路は⑥ 準備中)、効果音(サイコロ・カード・スライム・スタート)、共通の build/game.js · game.css · kgcommon.py、検算 code/check_dice・blackjack・slime.js、Gensparkの絵の指示文3種。仮の表紙は絵が来たら自動で切り替わる。
- v1.5 (2026-11-22): やさしい説明版(ai-lab-extend) — ①・② 助手の数式箱6つを「言葉で言うと → 図で見る → 数字で一度 → 式で書くと(折りたたみ)」の順に書き直し。画面にすぐ見える数式表示 ① 36→3か所、② 23→2か所(盤の大きさの表記を除く、code/formula_count.py)。30秒復習・器の段階の計算式を言葉に変えた。クイズ数・知識索引のノード数はそのまま。
- v1.4 (2026-11-21): 効果音を追加(build/sfx.js、音源ファイルなしでWeb Audioにより生成) — ② コインのチャリン・主判ボットの考え中/動揺・コインのすべり・成功・勝利のファンファーレ・無残なゲームオーバー、① 数字を置く音・ルール違反のブザー・完成のファンファーレ・レースの結果。効果音のオン/オフボタン(ブラウザに記憶)。
- v1.3 (2026-11-21): ② コインゲームのピクセルアート反映 — 表紙、1枚残しゲームの画面（港の酒場・アバボット・会話ウィンドウ・プレイヤーのハル／シア／モア選択・結果場面）、コイン移動テーブルの画面（金貨・銀貨がすべって移動）、目次カードのサムネイル。
- v1.2 (2026-11-21): ① 数独のピクセルアート表紙・場面2枚（器づくり、レース）を反映、目次カードのサムネイルを差し替え。
- v1.1 (2026-11-21): ② 大航海時代4のコインゲームを追加、目次 ③ 迷路（準備中）へ移動、① 整理の最後に ② へのリンク。共通の解説ボックスのスタイルを build/page.css に分離。
- v1.0 (2026-11-21): シリーズの目次と ① 数独の初公開。

---

<a id="uz"></a>

# AI bilan oʻynab oʻrganing seriyasi

Laboratoriya a’zolari Haru, Sia va Moa o‘yinchi sifatida o‘yinni o‘zlari yechadi, sun’iy intellekt xuddi shu o‘yinni qanday yechishini kuzatadi — laboratoriya sharhi seriyasi.

- Seriya mundarijasi: https://adminmrobo.github.io/ai_game_lab/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Qism | O‘yin | Mavzu | Sahifa |
|---|---|---|---|
| ① | Sudoku | Sun’iy intellekt sudokuni qanday yechadi? — Energiya modeli (idish yasash · to‘p dumalatish) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | Dengiz asri 4 tanga o‘yini | Sun’iy intellekt g‘alaba yo‘lini qanday topadi? — Orqadan hisoblash (o‘yin daraxti) · o‘zini o‘zi o‘ynab o‘rganish (Q-o‘rganish) · barcha yurishlarni topish (kenglik bo‘yicha qidirish) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | Dengiz asri 2 zar o‘yini | Sun’iy intellekt ehtimollikni qanday tanlaydi? — barcha holatlarni sanash (kombinatorika) · tashlab baholash (Monte-Karlo) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | Dengiz asri 2 blekjek | Sun’iy intellekt olish yoki to‘xtashni qanday hal qiladi? — dilerni hisoblash · qiymatlar jadvali (Bellman) · o‘ynab o‘rtacha olish (Monte-Karlo o‘rganish) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | Shilimshiq poygasi (Lineage shilimshiq poyga maydonidan moslashtirilgan) | Mustahkamlovchi o‘rganish noma’lum ehtimollikni qanday o‘rganadi? — izlash va foydalanish (ε-ochko‘z) · bonus berish (UCB) · holatga qarab tanlash (kontekstli bandit) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | Labirint | Tayyorlanmoqda | — |

## Til

Bu seriya asl koreys nusxasi va 6 ta tilda ko‘rinishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxati yoki pastki o‘ng burchakdagi 🌐 belgidan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreys sahifasiga birinchi marta kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi nusxaga o‘tiladi. Tarjima manzili orqali kirsangiz, o‘sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, shu tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Papka
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## Yig‘ish va tekshirish
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① Sudoku — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Sudoku qanday o‘yin | 4×4 mashq taxtasi, 9×9 oson va o‘rta |
| 2 | Jarimalarni sanash | Jarima ko‘zoynagi |
| 3 | Idish shaklida yasash | 2–6 bo‘sh joyli taxtaning barcha javoblarini jarima balandligida qurish |
| 4 | Nega "energiya" | To‘p qo‘yib ko‘ring |
| 5 | Idish yasash (o‘rganish) | Jarimalar jadvalini o‘rganish |
| 6 | To‘p dumalatish (xulosa) | Silkitishni sozlash, AI qaror burchagi |
| Poyga | Haru 0 · Sia 0,45 · Moa 0,9 | Bashorat, poyga, 10 martadan aylantirib ko‘rish |

Asosiy maqola: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

Tekshiruv (urug‘ qotirilgan 40 o‘yin): Haru 40 tasi kichik chuqurchada qoldi · Sia 40/40 muvaffaqiyat (o‘rtacha 959 qadam) · Moa 0/40

## ② Dengiz asri 4 tanga o‘yini — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Tanga o‘yinining ikki turi (1 tanga qoldirish · tanga ko‘chirish) | — |
| 2 | Ajdarbot va 1 tangani qoldirish | Boshlang‘ich sonini va birinchi yurishni tanlash, Haruning maslahati |
| 3 | Orqadan hisoblash (o‘yin daraxti) | 1–25 tanga g‘alaba/mag‘lubiyat jadvali, AI qaror burchagi (birinchi yurish doim foydalimi?) |
| 4 | O‘zini o‘ynab o‘rganish (Q-o‘rganish) | 1–1000 o‘yin ball jadvali, Ababot bilan 100 o‘yin |
| 5 | Tanga ko‘chirish — barcha yurishlarni topish (kenglik bo‘yicha qidirish) | Qo‘lda ko‘chirish, har yurishning joylashuvi, maqola tekshiruvi |
| Duel | Haru 10 o‘yin · Sia 100 o‘yin · Moa 1000 o‘yin bilan o‘rgatilgan AI va Ababot | Bashorat, duel |

Tekshiruv: yutqazadigan joylar 1, 5, 9, 13, 17, 21, 25 · Ababotga qarshi o‘rtacha g‘alaba (10 urug‘) 10 o‘yin 16 / 100 o‘yin 90 / 300 va undan ko‘p 100 · tanga ko‘chirish 10 xil joylashuv, eng qisqa 2 yurish · qidiruv xulosasidagi besh yurish yechimi 2-yurishda behuda, 4-yurishda oltin-oltin-oltin-kumush-kumush allaqachon.

Asl o‘yin rasmlari va qahramon rasmlari ishlatilmagan (faqat qoidalar tushuntirilgan). Piksel-art ko‘rsatma: `COVER_PROMPTS_ai_game_coin.md`

## ③ Dengiz asri 2 zar o‘yini — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Besh zarli poker (uch kishi, bir marta qayta tashlash), hadlar jadvali | — |
| 2 | Port stolidagi uch kishi | Ababot va chivinlar bilan o‘yin, Haruning maslahati (aniq g‘alaba ehtimoli) |
| 3 | Barcha holatlarni sanash | 7 776 ta holatni sanash, AI hukm burchagi (kombinatsiyalar qadri?) |
| 4 | Qayta tashlanadigan zarlarni tanlash (to‘liq sanash) | Har bir qoldirish holatining g‘alaba ehtimoli |
| 5 | Tashlab baholash (Monte-Karlo) | 10·100·1 000 marta tashlab, toʻgʻri chiziq bilan solishtirish |
| Duel | His · 30 marta · 300 marta · barcha holatlarni sanash | Bir xil 200 o‘yin, kutilgan g‘alaba foizi |

Tekshiruv (urugʻ belgilangan 1 500 oʻyin, kutilgan gʻalaba ulushi): sezgi 33,4% · 30 marta 33,2% · 300 marta 35,4% · hamma holatni sanash 35,7%. Birinchi tashlash kombinatsiyalari soni 6·150·300·240·1 200·1 800·3 600·480 (strit < fulhaus, yuqori juftlik < juftlik).

## ④ Dengiz asri 2 blekjek — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Faqat olish va to‘xtash bilan blekjek (diler 17da to‘xtaydi, cheksiz deck) | — |
| 2 | Diler AbaBot bilan bir oʻyin | Haruning maslahati (ikki kutilgan qiymat) |
| 3 | Dilerni hisoblash | Diler kartasiga qarab yakuniy natijalar taqsimoti |
| 4 | Qiymatlar jadvali (Bellman) | Olish/to‘xtash jadvali, AI qaror burchagi (16 bo‘lsa doim to‘xtashmi?) |
| 5 | O‘ynab o‘rtacha olish (Monte-Karlo o‘rganish, izlashni boshlash) | 1ming · 10ming · 100ming o‘yin o‘rganish, to‘g‘ri jadval bilan solishtirish |
| Duel | Dilerga taqlid · hech qachon ortiqcha ketmaslik · o‘rgangan jadval | Bir xil 20 000 o‘yin, yig‘ilgan chip grafigi |

Tekshiruv: diler 6 bo‘lganda ortiqcha ketish ehtimoli 42,3% · bir o‘yin o‘rtacha eng yaxshi jadval −2,42%, diler taqlidi −5,67%, ortiqcha ketmaslik −9,07% · 100 ming o‘yin o‘rgangan jadval to‘g‘ri javobi 192/200 (5 urug‘ o‘rtachasi).

## ⑤ Shilimshiq poygasi — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Laboratoriya shilimshiq poyga maydoni (5 shilimshiq, holat, belgilangan koeffitsiyent), ko‘p yo‘lli slot masalasi | — |
| 2 | Oʻzingiz qoʻllab-quvvatlang | Poyga ekrani, Haruning yozuv jadvali |
| 3 | Izlash va foydalanish (ε-ochko‘z) | ε 0 · 0,1 · 0,3, haqiqiy ulushni ochish, AI qaror burchagi (faqat mashhur shilimshiqmi?) |
| 4 | Bonus berish (UCB) | Uch usul × 20 marta × 1 000 poyga |
| 5 | Holatga qarab tanlash (kontekstli bandit) | (shilimshiq × holat) 15 xil o‘rtacha |
| Duel | Faqat Yumshoq · ε-ochko‘z · holatga qarab | Bir xil 1 000 poyga, kuki balansi grafigi |

Tekshiruv (200 000 poyga): qaytariladigan ulush Yumshoq 0,83 · Moʻngʻiloy 1,06 (yagona 1 dan katta) · 1 000 poyada Moʻngʻiloyni topish UCB 14/20, ε-ochgʻgʻ 9/20, tajribasiz 4/20 · kuki balansi holatni koʻrish +202, faqat Yumshoq −157.

Asl o‘yin rasmlari va qahramonlari (③④ KOEI «Dengiz asri 2», ⑤ NCsoft «Lineage» shilimshiqlari va NPClari) ishlatilmagan (faqat qoidalar va shakl tushuntirilgan, pul o‘rniga o‘quv chiplari va kukilar). Rasmlar Genspark bilan yaratilgan piksel-art (muqova, fon, sprite, natija sahnalari, `build/import_art.py` bilan WebP), rasm ko‘rsatmalari: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## Tuzatilgan joylar
- v1.7 (2026-11-27): ③·④·⑤ piksel-art joriy etildi — muqova va mundarija miniatyuralari, zar stoli va zar rasmlari, blekjek kartalar stoli, diler Ababot ifodasi va karta orqasi, shilimshiq poyga maydoni (rasmga mos yo‘laklar va finish chizig‘i), besh shilimshiq (sakrash rasmi bilan), uchala o‘yin natija sahnalari (build/game.js dagi natija qopqog‘i). Telefon ekranida stol joylashuvi tartibga keltirildi. Kassa rasmi to‘r naqshli muammo tufayli kechiktirildi.
- v1.6 (2026-11-27): ③ Dengiz asri 2 zar o‘yini · ④ Dengiz asri 2 blekjek · ⑤ Shilimshiq poygasi (kuchaytirilgan o‘rganish) qo‘shildi, mundarijada 3 karta (labirint ⑥ tayyorlanmoqda), ovoz effektlari (zar, karta, shilimshiq, start), umumiy build/game.js · game.css · kgcommon.py, tekshiruv code/check_dice · blackjack · slime.js, Genspark rasm ko‘rsatmalari 3 ta. Vaqtinchalik muqova rasm tayyor bo‘lganda avtomatik almashadi.
- v1.5 (2026-11-22): oson tushuntirish varianti (ai-lab-extend) — ①·② da yordamchi formula qutilari 6 ta qayta yozildi: 'so‘z bilan → rasmda ko‘rish → raqam bilan bir marta → formula bilan yozish (yig‘iladi)' tartibida. Ekranda ko‘rinadigan formulalar ①: 36→3 joy, ②: 23→2 joy (taxta o‘lchami yozuvi bundan mustasno, code/formula_count.py). 30 soniyalik takrorlash va idish bosqichidagi hisoblash formulalari so‘z bilan almashtirildi. Savollar soni va bilim indeksi tugunlari o‘zgarmadi.
- v1.4 (2026-11-21): ovoz effektlari qo‘shildi (build/sfx.js, audio fayl yo‘q, Web Audio bilan yaratilgan) — ② tanga jiringlashi, Ababot fikrlashi/xavotiri, tanga sirpanishi, muvaffaqiyat, g‘alaba fanfari, achchiq mag‘lubiyat; ① raqam qo‘yish, qoida buzilishi signali, to‘liq yechim fanfari, poyga natijasi. Ovozni yoqish/o‘chirish tugmasi (brauzerda eslab qolinadi).
- v1.3 (2026-11-21): ② Qirqqa o'yin piksel-san'ati qo'shildi — muqova, bitta tanga qoldirish o'yini ekrani (portdagi meyxona, AbaBot, muloqot oynasi, o'yinchi tanlash — Haru/Sia/Moa — va natija sahnasi), tangalarni ko'chirish stoli ekrani (oltin va kumush tangalar siljiydi), mundarija kartasi miniatyurasi.
- v1.2 (2026-11-21): ① Sudoku piksel-san'atli muqova va 2 ta sahna (idish yasash, poyga) qo'shildi; mundarija kartasi miniatyurasi almashtirildi.
- v1.1 (2026-11-21): ② Buyuk dengiz sayohati 4 tanga o'yini qo'shildi; mundarija ③ labirintga (tayyorlanmoqda) ko'chirildi; ① oxiriga ② ga havola qo'shildi. Umumiy izoh qutisi uslubi build/page.css ga ajratildi.
- v1.0 (2026-11-21): Seriya mundarijasi va ① Sudoku birinchi marta ochildi.

---

<a id="ru"></a>

# Серия «Игры с ИИ»

В этой серии научная лаборатория: Ха-ру, Сия и Моа играют в игры сами, а затем показываются, как ИИ играет в ту же игру.

- Оглавление серии: https://adminmrobo.github.io/ai_game_lab/index.ru.html
- Автор: Ан Сансун (генеральный директор M-Robo) · [о авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Выпуск | Игра | Тема | Страница |
|---|---|---|---|
| ① | Судоку | Как ИИ решает судоку? — модель энергии (лепка чаши · катание шарика) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | Монетная игра из «Пиратов Великой эпохи 4» | Как ИИ находит выигрышную стратегию? — рассуждение с конца (дерево игры) · обучение через самоигру (Q-обучение) · перебор всех ходов (поиск в ширину) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | Кости из «Пиратов Великой эпохи 2» | Как ИИ выбирает по вероятности? — подсчёт всех случаев · прикидка броском (Монте-Карло) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | Блэкджек из «Пиратов Великой эпохи 2» | Как ИИ решает, брать карту или нет? — анализ дилера · таблица ожидаемых значений (Беллман) · обучение на опыте (Монте-Карло) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | Гонка слаймов (адаптация трассы слаймов из «Lineage») | Как обучение с подкреплением учится неизвестным вероятностям? — исследование и использование (ε-жадность) · бонус за неизвестное (UCB) · выбор по состоянию (контекстный бандит) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | Лабиринт | В разработке | — |

## Язык

Эта серия доступна на корейском оригинале и на шести иностранных языках.

- Как выбрать: в меню наверху выберите язык в 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Адрес переводной версии открывается без перехода.
- Добавьте `?lang=en`, как в примере, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Папка
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## Сборка и проверка
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① Судоку — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Что такое судоку | Тренировочная доска 4×4, 9×9 лёгкая и обычная |
| 2 | Подсчёт штрафов | Лупа штрафов |
| 3 | Лепка чаши | Все ответы для досок с 2–6 пустыми ячейками — как высоты чаши |
| 4 | Почему «энергия» | Пусти шарик |
| 5 | Лепка чаши (обучение) | Учим таблицу штрафов |
| 6 | Катание шарика (вывод) | Настройка встряски, блок «ИИ решает» |
| Гонка | Ха-ру 0 · Сия 0.45 · Моа 0.9 | Прогноз, гонка, 10 раундов |

Основная статья: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

Проверка (фиксированный seed, 40 раундов): Ха-ру 40 из 40 застряли в маленькой яме · Сия 40/40 успех (в среднем 959 шагов) · Моа 0/40

## ② Монетная игра из «Пиратов Великой эпохи 4» — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Две монетные игры (оставить 1 монету · передвинуть монеты) | — |
| 2 | Джуфбот и монетная игра «оставь одну» | Выбор количества монет и первого хода, совет Ха-ру |
| 3 | Рассуждение с конца (дерево игры) | Таблица побед/поражений для 1–25 монет, блок «ИИ решает» (первый ход всегда выгоден?) |
| 4 | Обучение через самоигру (Q-обучение) | Таблица очков за 1–1000 партий, Джуфбот и 100 партий |
| 5 | Передвинуть монеты — перебор всех ходов (поиск в ширину) | Ручной ход, расстановка по ходам, проверка по статье |
| Поединок | ИИ, обученный Ха-ру (10 партий), Сией (100) и Моа (1000), против Джуфбота | Прогноз, поединок |

Проверка: проигрышные позиции 1, 5, 9, 13, 17, 21, 25 · средняя победа против Джуфбота (10 семян) 10 партий 16 / 100 партий 90 / 300 и более 100 · расстановка «передвинуть монеты», 10 вариантов, минимум 2 хода · в пятиходовом решении из поиска второй ход — пустой, и на четвёртом уже «ёёё».

Оригинальные игровые картинки и изображения персонажей не использовались (только описание правил). Промпт для пиксель-арта: `COVER_PROMPTS_ai_game_coin.md`

## ③ Кости из «Пиратов Великой эпохи 2» — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Покер с пятью костями (три игрока, одна переброска), таблица комбинаций | — |
| 2 | Три игрока за столом | Игра с Джуфботом и Ко-Ко, совет Ха-ру (точная вероятность) |
| 3 | Подсчёт всех случаев | Перебор 7 776 исходов, блок ИИ-решения (старшинство комбинаций?) |
| 4 | Выбор, какие кости перебросить (полный перебор) | Вероятность победы при каждом варианте оставить кости |
| 5 | Прикидка броском (Монте-Карло) | Бросаем по 10, 100, 1 000 раз и сравниваем с правильным ответом |
| Поединок | Чутьё · 30 раз · 300 раз · подсчёт всех случаев | 200 одинаковых партий, ожидаемый процент побед |

Проверка (фиксированное зерно, 1 500 партий, ожидаемый шанс): интуиция 33.4% · 30 раз 33.2% · 300 раз 35.4% · перебор всех 35.7%. Число исходов первого броска по комбинациям: 6·150·300·240·1 200·1 800·3 600·480 (стрит < фулл-хаус, старшая карта < одна пара).

## ④ Блэкджек из «Пиратов Великой эпохи 2» — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Блэкджек только с «взять» и «стоп» (дилер берёт до 17, колода бесконечная) | — |
| 2 | Партия с дилером Джуфботом | Совет Ха-ру (два ожидаемых значения) |
| 3 | Анализ дилера | Распределение итогов по карте дилера |
| 4 | Таблица ожидаемых значений (Беллман) | Таблица «взять/стоп», блок «ИИ решает» (при 16 всегда стоп?) |
| 5 | Обучение на опыте (Монте-Карло, начало исследования) | Обучение на 1 тыс., 10 тыс. и 100 тыс. раздачах, сравнение с эталонной таблицей |
| Поединок | Имитация дилера · никогда не перебор · выученная таблица | 20 000 одинаковых раздач, график накопленных фишек |

Проверка: при карте дилера 6 перебор 42.3% · средний лучший итог −2.42% за раздачу, имитация дилера −5.67%, без перебора −9.07% · таблица после 100 тыс. раздач совпадает с эталоном в 192/200 (среднее по 5 семенам).

## ⑤ Гонка слаймов — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Лаборатория слаймов (5 слаймов, состояния, фиксированные выплаты), задача с многоруким бандитом | — |
| 2 | Ставить самому | Экран гонки, журнал Ха-ру |
| 3 | Исследование и использование (ε-жадность) | ε 0 · 0.1 · 0.3, раскрытие настоящих долей, блок «ИИ решает» (только популярный слайм?) |
| 4 | Бонус за неизвестное (UCB) | Три способа × 20 раз × 1 000 гонок |
| 5 | Выбор по состоянию (контекстный бандит) | Среднее по 15 вариантам (слайм × состояние) |
| Поединок | Только «Мянгиги» · ε-жадность · по состоянию | Одни и те же 1 000 гонок, график печенек |

Проверка (200 000 гонок): возвращаемая доля Мялыш 0.83 · Комочек 1.06 (единственный больше 1) · найден Комочек за 1 000 гонок: UCB 14/20, ε-жадный 9/20, без исследования 4/20 · доход в печеньках: выбор по состоянию +202, только Мялыш −157.

Оригинальные игровые картинки и персонажи (③④ KOEI «Пираты Великой эпохи 2», ⑤ NCsoft «Lineage» — слаймы и NPC) не использовались (только правила и структура, деньги заменены тренировочными фишками и кукисами). Картинки — пиксель-арт, созданный в Genspark (обложки, фон, спрайты, сцены результатов; конверсия в WebP — `build/import_art.py`). Промпты: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## Исправления
- v1.7 (2026-11-27): пиксель-арт для ③ ④ ⑤ — обложки и миниатюры оглавления, стол и кости в «Костях», карточные столы, рубашки карт и мимика дилера-Джуфбота в блэкджеке, трасса слаймов (дорожки и финиш по картинке), пять слаймов (включая прыжковые кадры), сцены результатов трёх игр (обложки результатов в build/game.js). Исправлена раскладка столов на мобильном. Картинка кассы отложена из-за сетки.
- v1.6 (2026-11-27): добавлены ③ Кости «Пиратов Великой эпохи 2», ④ Блэкджек «Пиратов Великой эпохи 2», ⑤ Гонка слаймов (обучение с подкреплением); в оглавлении три карточки (лабиринт — ⑥ в разработке), звуки (кости, карты, слаймы, старт), общие build/game.js·game.css·kgcommon.py, проверки code/check_dice·blackjack·slime.js, три промпта для Genspark. Временная обложка заменится автоматически, когда появятся картинки.
- v1.5 (2026-11-22): облегчённая версия (ai-lab-extend) — шесть блоков формул ассистента в ① и ② переписаны в порядке «словами → картинкой → на числах → формулой (свёрнуто)». Формулы, видимые сразу на экране: ① 36→3, ② 23→2 (без обозначений размера доски, code/formula_count.py). Расчёты в 30-секундном повторении и на этапах чаши переписаны словами. Число тестов и узлов Указателя знаний не изменилось.
- v1.4 (2026-11-21): добавлены звуки (build/sfx.js, без звуковых файлов, через Web Audio) — ② звон монет, ИИ думает/растерян, скольжение монет, успех, фанфары победы, трагичный конец; ① звук установки числа, сигнал нарушения, фанфары при заполнении, результат гонки. Кнопка включения/выключения звука (запоминается в браузере).
- v1.3 (2026-11-21): ② Пиксельная графика игры с монетами — обложка, экран игры «Оставить 1 монету» (портовая таверна, АбаБот, окно диалога, выбор игроков Хару/Сия/Моа, сцена результата), экран стола «Перенос монет» (золотые и серебряные монеты скользят при перемещении), миниатюры карточек оглавления.
- v1.2 (2026-11-21): ① Пиксельная обложка судоку и две сцены (создание миски, гонки) обновлены, миниатюра карточки оглавления заменена.
- v1.1 (2026-11-21): ② Добавлена игра с монетами «Эпоха великих открытий 4», в оглавлении ③ Лабиринт (в разработке) перенесён, ① в конце раздела добавлена ссылка на ②. Стиль общих блоков пояснений вынесен в build/page.css.
- v1.0 (2026-11-21): Оглавление серии и первая публикация ① Судоку.

---

<a id="vi"></a>

# Loạt game với AI

Đây là loạt giải thích trong phòng thí nghiệm, nơi Haru, Sia và Moa, các thành viên trong phòng, trực tiếp chơi và theo dõi cách AI giải cùng game.

- Mục lục loạt: https://adminmrobo.github.io/ai_game_lab/index.vi.html
- Bài viết: Ahn Sangsun (Giám đốc (Công ty) M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Phần | Trò chơi | Chủ đề | Trang |
|---|---|---|---|
| ① | Sudoku | AI giải sudoku như thế nào? — Mô hình năng lượng (nặn bát · lăn bóng) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | Game đồng xu Đại hàng hải 4 | AI tìm nước thắng như thế nào? — Tính ngược từ cuối (cây trò chơi) · Tự chơi để học (học Q) · Tìm mọi nước (tìm theo chiều rộng) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | Xúc xắc Đại hàng hải 2 | AI chọn theo xác suất như thế nào? — Đếm mọi trường hợp (số trường hợp) · Gieo thử để ước lượng (Monte Carlo) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | Blackjack Đại hàng hải 2 | AI quyết định rút hay dừng như thế nào? — Suy từ phía nhà cái · Bảng kỳ vọng (Bellman) · Chơi rồi lấy trung bình (Monte Carlo học) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | Đua slime (phỏng theo trường đua slime Lineage) | Học tăng cường học xác suất chưa biết như thế nào? — Thăm dò và khai thác (ε-tham lam) · Thưởng thêm (UCB) · Xem trạng thái rồi chọn (bandit ngữ cảnh) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | Mê cung | Đang chuẩn bị | — |

## Ngôn ngữ

Loạt này có bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn từ hộp 🌐 Ngôn ngữ ở menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Khi vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` (ví dụ) vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Thư mục
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## Build và kiểm tra
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
③~⑤ 본문의 `@@이름@@` 숫자는 검산 스크립트가 적은 `nums.json`에서 채웁니다. 표지 그림 `<게임>/img/<게임>_cover.webp`(+`_960`)을 넣으면 빌드가 임시 표지·목차 썸네일을 그림으로 바꿉니다.
새 게임을 더할 때는 `build/<게임>/`에 원본을 두고 `build/build.js`의 `GAMES` 목록과 `build/series/index.src.html`의 카드를 함께 고칩니다.

## ① Sudoku — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Sudoku là game thế nào | Bảng luyện 4×4, 9×9 dễ · vừa |
| 2 | Đếm phạt | Kính lúp phạt |
| 3 | Dựng hình bát | Vẽ chồng độ cao phạt của mọi đáp án các bảng có 2 đến 6 ô trống |
| 4 | Vì sao gọi là "năng lượng" | Thả bóng thử |
| 5 | Nặn bát (học) | Học bảng phạt |
| 6 | Lăn bóng (suy luận) | Điều chỉnh lắc, mục AI phán đoán |
| Cuộc đua | Haru 0 · Sia 0,45 · Moa 0,9 | Dự đoán, đua, quay 10 ván |

Bài báo gốc: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

Kiểm tra (hạt giống cố định 40 ván): Haru 40/40 ván đều kẹt trong hố nhỏ · Sia 40/40 thành công (trung bình 959 bước) · Moa 0/40

## ② Game đồng xu Đại hàng hải 4 — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Hai game đồng xu (giữ 1 đồng xu · chuyển đồng xu) | — |
| 2 | AbaBot và trò để lại 1 đồng | Chọn số lượng ban đầu và người đi trước, lời gợi ý của Haru |
| 3 | Tính ngược từ cuối (cây trò chơi) | Bảng thắng thua 1~25 đồng, mục AI phán đoán (người đi trước luôn có lợi?) |
| 4 | Tự chơi để học (Q-learning) | Bảng điểm 1~1000 ván, AbaBot và 100 ván |
| 5 | Chuyển đồng xu — tìm mọi nước (tìm theo chiều rộng) | Tự chuyển, bố trí theo nước, kiểm tra bài hướng dẫn |
| Đối đầu | AI được luyện 10 ván của Haru · 100 ván của Sia · 1000 ván của Moa đấu với AbaBot | Dự đoán, đối đầu |

Kiểm tính: ô thua 1, 5, 9, 13, 17, 21, 25 · thắng trung bình trước AbaBot (10 hạt giống) 10 ván 16 / 100 ván 90 / từ 300 ván trở lên 100 · 10 cách xếp trò dời đồng xu, ngắn nhất 2 nước · lời giải năm nước trong phần tóm tắt tìm kiếm: nước thứ 2 là nước thừa, đến nước thứ 4 đã ra bạc bạc vàng vàng vàng.

Không dùng tranh và nhân vật của game gốc (chỉ mô tả luật). Hướng dẫn pixel art: `COVER_PROMPTS_ai_game_coin.md`

## ③ Xúc xắc Đại hàng hải 2 — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Poker năm xúc xắc của ba người (được gieo lại một lần), bảng bộ | — |
| 2 | Ba người ngồi quanh bàn quán rượu | Đấu với AbaBot và ếch ruồi, lời gợi ý của Haru (xác suất thắng chính xác) |
| 3 | Đếm mọi trường hợp | Đếm 7.776 trường hợp, mục AI phán đoán (bộ bài có thứ tự quý như thế nào?) |
| 4 | Chọn xúc xắc để gieo lại (liệt kê đầy đủ) | Xác suất thắng khi giữ theo từng tình huống |
| 5 | Gieo thử để ước lượng (Monte Carlo) | Gieo 10, 100, 1.000 lần rồi so với đường đáp đúng |
| Đối đầu | Cảm · 30 lần · 300 lần · đếm mọi trường hợp | 200 ván giống nhau, tỉ lệ thắng kỳ vọng |

Kiểm tra (hạt giống cố định 1.500 ván, tỷ lệ thắng kỳ vọng): đoán 33,4% · 30 lần 33,2% · 300 lần 35,4% · đếm mọi trường hợp 35,7%. Số trường hợp của hạng bài tung đầu: 6·150·300·240·1.200·1.800·3.600·480 (sảnh < cù lũ, không đôi < một đôi).

## ④ Blackjack Đại hàng hải 2 — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Blackjack chỉ có rút và dừng (nhà cái dừng ở 17, bộ bài vô hạn) | — |
| 2 | Một ván với AbaBot làm nhà cái | Lời gợi ý của Haru (hai kỳ vọng) |
| 3 | Suy từ nhà cái | Phân bố kết quả cuối theo lá bài nhà cái |
| 4 | Bảng kỳ vọng (Bellman) | Bảng rút/dừng, mục AI phán đoán (16 thì luôn dừng?) |
| 5 | Chơi rồi lấy trung bình (Monte Carlo học, bắt đầu thăm dò) | Học 1 nghìn, 10 nghìn, 100 nghìn ván, so với bảng đáp đúng |
| Đối đầu | Bắt chước nhà cái · không bao giờ quá · bảng đã học | Cùng 20 nghìn ván bài, biểu đồ chip tích lũy |

Kiểm tra: khi nhà cái là 6 thì xác suất quá là 42,3% · trung bình mỗi ván bảng tốt nhất −2,42%, bắt chước nhà cái −5,67%, không quá −9,07% · học 100 nghìn ván, trùng đáp đúng 192/200 (trung bình 5 hạt giống).

## ⑤ Đua slime — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Đường đua slime của phòng (5 con, trạng thái, tỉ lệ cố định), bài toán máy đánh bạc nhiều khe | — |
| 2 | Cổ vũ trực tiếp | Màn đua, bảng ghi chép của Haru |
| 3 | Thăm dò và khai thác (ε-tham lam) | ε 0 · 0,1 · 0,3, mở phần thưởng thật, mục AI phán đoán (chỉ con đang nổi?) |
| 4 | Thưởng thêm (UCB) | Ba cách × 20 lần × 1.000 cuộc đua |
| 5 | Xem trạng thái rồi chọn (bandit ngữ cảnh) | Trung bình 15 trường hợp (slime × trạng thái) |
| Đối đầu | Chỉ Mallang · ε-tham lam · xem trạng thái | Cùng 1.000 cuộc đua, biểu đồ thu chi bánh quy |

Kiểm chứng (200 nghìn lượt đua): phần thưởng trung bình Malang 0,83 · Mongri 1,06 (duy nhất vượt 1) · với 1.000 lượt tìm được Mongri UCB 14/20, ε-tham lam 9/20, không khám phá 4/20 · cân bằng cookie xem trạng thái +202, chỉ Malang −157.

Không dùng tranh và nhân vật của game gốc (③④ KOEI 「Đại hàng hải 2」, ⑤ NC Soft 「Lineage」 slime và NPC): chỉ mô tả luật và khung (thay tiền bằng chip thực hành, bánh quy). Tranh là pixel art làm bằng Genspark (bìa, nền, sprite, cảnh kết quả, chuyển WebP bằng `build/import_art.py`), hướng dẫn tranh: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## Nội dung đã sửa
- v1.7 (2026-11-27): phản ánh pixel art ③·④·⑤ — thumbnail bìa và mục lục, bàn xúc xắc và hình xúc xắc, bàn bài blackjack, biểu cảm trợ lý AbaBot và mặt sau lá bài, đường đua slime (bố trí làn và vạch đích theo tranh), năm con slime (kèm hình nhảy), cảnh kết quả ba game (lớp phủ kết quả trong build/game.js). Chỉnh bố trí bàn trên màn hình điện thoại. Tranh quầy vé được giữ lại do vấn đề họa tiết lưới.
- v1.6 (2026-11-27): thêm ③ Xúc xắc Đại hàng hải 2 · ④ Blackjack Đại hàng hải 2 · ⑤ Đua slime (học tăng cường), mục lục 3 thẻ (mê cung là ⑥ đang chuẩn bị), hiệu ứng âm thanh (xúc xắc, lá bài, slime, xuất phát), build/game.js · game.css · kgcommon.py dùng chung, kiểm tra code/check_dice · blackjack · slime.js, 3 hướng dẫn tranh Genspark. Bìa tạm tự chuyển khi có tranh.
- v1.5 (2026-11-22): bản giải thích dễ (ai-lab-extend) — viết lại 6 hộp công thức của trợ lý trong ① và ② theo thứ tự 'nói bằng lời → xem bằng hình → thử bằng số → viết công thức (gấp)'. Số công thức hiện trực tiếp: ① 36→3 chỗ, ② 23→2 chỗ (không tính ghi kích thước bảng, code/formula_count.py). Đổi công thức tính trong bước 30 giây ôn tập và nặn bát thành lời. Số câu đố và số nút chỉ mục kiến thức không đổi.
- v1.4 (2026-11-21): thêm hiệu ứng âm thanh (build/sfx.js, tạo bằng Web Audio không cần file âm thanh) — ② tiếng đồng xu leng keng, tiếng suy nghĩ/hoảng của AbaBot, tiếng đồng xu trượt, tiếng thành công, kèn chiến thắng, tiếng thua thảm; ① tiếng đặt số, còi báo vi phạm luật, kèn hoàn thành, kết quả đua. Thêm nút bật/tắt âm thanh (được trình duyệt ghi nhớ).
- v1.3 (2026-11-21): ② Đã thêm pixel art trò chơi đồng xu — bìa, màn hình trò chơi Giữ lại 1 đồng xu (quán rượu bến cảng, AbaBot, khung hội thoại, chọn nhân vật Haru/Sia/Moa, cảnh kết quả), màn hình bàn Di chuyển đồng xu (đồng vàng và bạc trượt sang vị trí mới), ảnh thu nhỏ thẻ mục lục.
- v1.2 (2026-11-21): ① Đã cập nhật bìa pixel art Sudoku và hai cảnh (tạo bát, đua), thay ảnh thu nhỏ thẻ mục lục.
- v1.1 (2026-11-21): ② Đã thêm trò chơi đồng xu Đại hàng hải 4; mục lục ③ chuyển sang Mê cung (đang chuẩn bị); liên kết ② ở cuối phần ①. Đã tách kiểu khung giải thích chung sang build/page.css.
- v1.0 (2026-11-21): Mục lục loạt bài và công bố đầu tiên ① Sudoku.

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Loạt game với AI

Đây là loạt giải thích trong phòng thí nghiệm, nơi Haru, Sia và Moa, các thành viên trong phòng, trực tiếp chơi và theo dõi cách AI giải cùng game.

- Mục lục loạt: https://adminmrobo.github.io/ai_game_lab/index.vi.html
- Bài viết: Ahn Sangsun (Giám đốc (Công ty) M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Phần | Trò chơi | Chủ đề | Trang |
|---|---|---|---|
| ① | Sudoku | AI giải sudoku như thế nào? — Mô hình năng lượng (nặn bát · lăn bóng) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | Game đồng xu Đại hàng hải 4 | AI tìm nước thắng như thế nào? — Tính ngược từ cuối (cây trò chơi) · Tự chơi để học (học Q) · Tìm mọi nước (tìm theo chiều rộng) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | Xúc xắc Đại hàng hải 2 | AI chọn theo xác suất như thế nào? — Đếm mọi trường hợp (số trường hợp) · Gieo thử để ước lượng (Monte Carlo) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | Blackjack Đại hàng hải 2 | AI quyết định rút hay dừng như thế nào? — Suy từ phía nhà cái · Bảng kỳ vọng (Bellman) · Chơi rồi lấy trung bình (Monte Carlo học) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | Đua slime (phỏng theo trường đua slime Lineage) | Học tăng cường học xác suất chưa biết như thế nào? — Thăm dò và khai thác (ε-tham lam) · Thưởng thêm (UCB) · Xem trạng thái rồi chọn (bandit ngữ cảnh) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | Mê cung | Đang chuẩn bị | — |

## Ngôn ngữ

Loạt này có bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn từ hộp 🌐 Ngôn ngữ ở menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Khi vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` (ví dụ) vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Thư mục
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## Build và kiểm tra
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
Các số `@@tên@@` trong phần ③~⑤ được điền từ `nums.json` do script kiểm tra ghi lại. Khi đặt ảnh bìa `<게임>/img/<게임>_cover.webp` (+`_960`), bản dựng sẽ thay ảnh bìa tạm và ảnh thu nhỏ mục lục bằng ảnh thật.
Khi thêm một trò chơi mới, đặt bản gốc vào `build/<게임>/` rồi cập nhật đồng thời danh sách `GAMES` trong `build/build.js` và thẻ tương ứng trong `build/series/index.src.html`.

## ① Sudoku — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Sudoku là game thế nào | Bảng luyện 4×4, 9×9 dễ · vừa |
| 2 | Đếm phạt | Kính lúp phạt |
| 3 | Dựng hình bát | Vẽ chồng độ cao phạt của mọi đáp án các bảng có 2 đến 6 ô trống |
| 4 | Vì sao gọi là "năng lượng" | Thả bóng thử |
| 5 | Nặn bát (học) | Học bảng phạt |
| 6 | Lăn bóng (suy luận) | Điều chỉnh lắc, mục AI phán đoán |
| Cuộc đua | Haru 0 · Sia 0,45 · Moa 0,9 | Dự đoán, đua, quay 10 ván |

Bài báo gốc: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

Kiểm tra (hạt giống cố định 40 ván): Haru 40/40 ván đều kẹt trong hố nhỏ · Sia 40/40 thành công (trung bình 959 bước) · Moa 0/40

## ② Game đồng xu Đại hàng hải 4 — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Hai game đồng xu (giữ 1 đồng xu · chuyển đồng xu) | — |
| 2 | AbaBot và trò để lại 1 đồng | Chọn số lượng ban đầu và người đi trước, lời gợi ý của Haru |
| 3 | Tính ngược từ cuối (cây trò chơi) | Bảng thắng thua 1~25 đồng, mục AI phán đoán (người đi trước luôn có lợi?) |
| 4 | Tự chơi để học (Q-learning) | Bảng điểm 1~1000 ván, AbaBot và 100 ván |
| 5 | Chuyển đồng xu — tìm mọi nước (tìm theo chiều rộng) | Tự chuyển, bố trí theo nước, kiểm tra bài hướng dẫn |
| Đối đầu | AI được luyện 10 ván của Haru · 100 ván của Sia · 1000 ván của Moa đấu với AbaBot | Dự đoán, đối đầu |

Kiểm tính: ô thua 1, 5, 9, 13, 17, 21, 25 · thắng trung bình trước AbaBot (10 hạt giống) 10 ván 16 / 100 ván 90 / từ 300 ván trở lên 100 · 10 cách xếp trò dời đồng xu, ngắn nhất 2 nước · lời giải năm nước trong phần tóm tắt tìm kiếm: nước thứ 2 là nước thừa, đến nước thứ 4 đã ra bạc bạc vàng vàng vàng.

Không dùng tranh và nhân vật của game gốc (chỉ mô tả luật). Hướng dẫn pixel art: `COVER_PROMPTS_ai_game_coin.md`

## ③ Xúc xắc Đại hàng hải 2 — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Poker năm xúc xắc của ba người (được gieo lại một lần), bảng bộ | — |
| 2 | Ba người ngồi quanh bàn quán rượu | Đấu với AbaBot và ếch ruồi, lời gợi ý của Haru (xác suất thắng chính xác) |
| 3 | Đếm mọi trường hợp | Đếm 7.776 trường hợp, mục AI phán đoán (bộ bài có thứ tự quý như thế nào?) |
| 4 | Chọn xúc xắc để gieo lại (liệt kê đầy đủ) | Xác suất thắng khi giữ theo từng tình huống |
| 5 | Gieo thử để ước lượng (Monte Carlo) | Gieo 10, 100, 1.000 lần rồi so với đường đáp đúng |
| Đối đầu | Cảm · 30 lần · 300 lần · đếm mọi trường hợp | 200 ván giống nhau, tỉ lệ thắng kỳ vọng |

Kiểm tra (hạt giống cố định 1.500 ván, tỷ lệ thắng kỳ vọng): đoán 33,4% · 30 lần 33,2% · 300 lần 35,4% · đếm mọi trường hợp 35,7%. Số trường hợp của hạng bài tung đầu: 6·150·300·240·1.200·1.800·3.600·480 (sảnh < cù lũ, không đôi < một đôi).

## ④ Blackjack Đại hàng hải 2 — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Blackjack chỉ có rút và dừng (nhà cái dừng ở 17, bộ bài vô hạn) | — |
| 2 | Một ván với AbaBot làm nhà cái | Lời gợi ý của Haru (hai kỳ vọng) |
| 3 | Suy từ nhà cái | Phân bố kết quả cuối theo lá bài nhà cái |
| 4 | Bảng kỳ vọng (Bellman) | Bảng rút/dừng, mục AI phán đoán (16 thì luôn dừng?) |
| 5 | Chơi rồi lấy trung bình (Monte Carlo học, bắt đầu thăm dò) | Học 1 nghìn, 10 nghìn, 100 nghìn ván, so với bảng đáp đúng |
| Đối đầu | Bắt chước nhà cái · không bao giờ quá · bảng đã học | Cùng 20 nghìn ván bài, biểu đồ chip tích lũy |

Kiểm tra: khi nhà cái là 6 thì xác suất quá là 42,3% · trung bình mỗi ván bảng tốt nhất −2,42%, bắt chước nhà cái −5,67%, không quá −9,07% · học 100 nghìn ván, trùng đáp đúng 192/200 (trung bình 5 hạt giống).

## ⑤ Đua slime — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Đường đua slime của phòng (5 con, trạng thái, tỉ lệ cố định), bài toán máy đánh bạc nhiều khe | — |
| 2 | Cổ vũ trực tiếp | Màn đua, bảng ghi chép của Haru |
| 3 | Thăm dò và khai thác (ε-tham lam) | ε 0 · 0,1 · 0,3, mở phần thưởng thật, mục AI phán đoán (chỉ con đang nổi?) |
| 4 | Thưởng thêm (UCB) | Ba cách × 20 lần × 1.000 cuộc đua |
| 5 | Xem trạng thái rồi chọn (bandit ngữ cảnh) | Trung bình 15 trường hợp (slime × trạng thái) |
| Đối đầu | Chỉ Mallang · ε-tham lam · xem trạng thái | Cùng 1.000 cuộc đua, biểu đồ thu chi bánh quy |

Kiểm chứng (200 nghìn lượt đua): phần thưởng trung bình Malang 0,83 · Mongri 1,06 (duy nhất vượt 1) · với 1.000 lượt tìm được Mongri UCB 14/20, ε-tham lam 9/20, không khám phá 4/20 · cân bằng cookie xem trạng thái +202, chỉ Malang −157.

Không dùng tranh và nhân vật của game gốc (③④ KOEI 「Đại hàng hải 2」, ⑤ NC Soft 「Lineage」 slime và NPC): chỉ mô tả luật và khung (thay tiền bằng chip thực hành, bánh quy). Tranh là pixel art làm bằng Genspark (bìa, nền, sprite, cảnh kết quả, chuyển WebP bằng `build/import_art.py`), hướng dẫn tranh: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## Nội dung đã sửa
- v1.7 (2026-11-27): phản ánh pixel art ③·④·⑤ — thumbnail bìa và mục lục, bàn xúc xắc và hình xúc xắc, bàn bài blackjack, biểu cảm trợ lý AbaBot và mặt sau lá bài, đường đua slime (bố trí làn và vạch đích theo tranh), năm con slime (kèm hình nhảy), cảnh kết quả ba game (lớp phủ kết quả trong build/game.js). Chỉnh bố trí bàn trên màn hình điện thoại. Tranh quầy vé được giữ lại do vấn đề họa tiết lưới.
- v1.6 (2026-11-27): thêm ③ Xúc xắc Đại hàng hải 2 · ④ Blackjack Đại hàng hải 2 · ⑤ Đua slime (học tăng cường), mục lục 3 thẻ (mê cung là ⑥ đang chuẩn bị), hiệu ứng âm thanh (xúc xắc, lá bài, slime, xuất phát), build/game.js · game.css · kgcommon.py dùng chung, kiểm tra code/check_dice · blackjack · slime.js, 3 hướng dẫn tranh Genspark. Bìa tạm tự chuyển khi có tranh.
- v1.5 (2026-11-22): bản giải thích dễ (ai-lab-extend) — viết lại 6 hộp công thức của trợ lý trong ① và ② theo thứ tự 'nói bằng lời → xem bằng hình → thử bằng số → viết công thức (gấp)'. Số công thức hiện trực tiếp: ① 36→3 chỗ, ② 23→2 chỗ (không tính ghi kích thước bảng, code/formula_count.py). Đổi công thức tính trong bước 30 giây ôn tập và nặn bát thành lời. Số câu đố và số nút chỉ mục kiến thức không đổi.
- v1.4 (2026-11-21): thêm hiệu ứng âm thanh (build/sfx.js, tạo bằng Web Audio không cần file âm thanh) — ② tiếng đồng xu leng keng, tiếng suy nghĩ/hoảng của AbaBot, tiếng đồng xu trượt, tiếng thành công, kèn chiến thắng, tiếng thua thảm; ① tiếng đặt số, còi báo vi phạm luật, kèn hoàn thành, kết quả đua. Thêm nút bật/tắt âm thanh (được trình duyệt ghi nhớ).
- v1.3 (2026-11-21): ② Đã thêm pixel art trò chơi đồng xu — bìa, màn hình trò chơi Giữ lại 1 đồng xu (quán rượu bến cảng, AbaBot, khung hội thoại, chọn nhân vật Haru/Sia/Moa, cảnh kết quả), màn hình bàn Di chuyển đồng xu (đồng vàng và bạc trượt sang vị trí mới), ảnh thu nhỏ thẻ mục lục.
- v1.2 (2026-11-21): ① Đã cập nhật bìa pixel art Sudoku và hai cảnh (tạo bát, đua), thay ảnh thu nhỏ thẻ mục lục.
- v1.1 (2026-11-21): ② Đã thêm trò chơi đồng xu Đại hàng hải 4; mục lục ③ chuyển sang Mê cung (đang chuẩn bị); liên kết ② ở cuối phần ①. Đã tách kiểu khung giải thích chung sang build/page.css.
- v1.0 (2026-11-21): Mục lục loạt bài và công bố đầu tiên ① Sudoku.

---

<a id="en"></a>

# AI Game Series

A lab commentary series where lab family members Haru, Sia, and Moa play the games themselves, and then follow how the AI plays the same games.

- Series table of contents: https://adminmrobo.github.io/ai_game_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Episode | Game | Topic | Page |
|---|---|---|---|
| ① | Sudoku | How does AI solve Sudoku? — energy models (building a bowl, rolling a ball) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | Age of Sail 4 coin game | How does AI find a winning strategy? — working backward (game tree), learning by self-play (Q-learning), finding all moves (breadth-first search) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | Age of Sail 2 Dice | How does AI choose with probability? — counting all cases (combinatorics), estimating by rolling (Monte Carlo) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | Age of Sail 2 Blackjack | How does AI decide whether to hit or stand? — working out the dealer, a value table (Bellman), trying and averaging (Monte Carlo learning) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | Slime Race (adapted from the Lineage slime racetrack) | How does reinforcement learning learn unknown probabilities? — exploring vs. using (ε-greedy), giving bonuses (UCB), choosing while seeing the state (contextual bandits) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | Maze | Coming soon | — |

## Language

This series is available in the Korean original and six translated versions.

- How to choose: use the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your chosen language is remembered by the browser.
- Automatic switching: on a first visit to the Korean page, if the browser language is supported it moves to that language version. Opening a translated address keeps it as is.
- Add `?lang=en` (for example) to the end of the address to open that language directly.
- Language files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Folder
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## Build and check
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
Các số `@@tên@@` trong phần ③~⑤ được điền từ `nums.json` do script kiểm tra ghi lại. Khi đặt ảnh bìa `<게임>/img/<게임>_cover.webp` (+`_960`), bản dựng sẽ thay ảnh bìa tạm và ảnh thu nhỏ mục lục bằng ảnh thật.
Khi thêm một trò chơi mới, đặt bản gốc vào `build/<게임>/` rồi cập nhật đồng thời danh sách `GAMES` trong `build/build.js` và thẻ tương ứng trong `build/series/index.src.html`.

## ① Sudoku — overview
| Step | Content | Try it yourself |
|---|---|---|
| 1 | What kind of game is Sudoku? | 4×4 practice board, 9×9 easy and normal |
| 2 | Counting penalties | Penalty magnifier |
| 3 | Building the bowl shape | Standing all answers of the 2–6 empty-cell board on the penalty height |
| 4 | Why "energy"? | Drop the ball |
| 5 | Building the bowl (learning) | Learning the penalty table |
| 6 | Rolling the ball (inference) | Shaking control, AI judgment corner |
| Race | Haru 0 · Sia 0.45 · Moa 0.9 | Predict, race, run 10 rounds each |

Source paper: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

Check run (40 rounds with fixed seed): Haru 40/40 stuck in a small dip · Sia 40/40 success (average 959 steps) · Moa 0/40

## ② Age of Sail 4 coin game — overview
| Step | Content | Try it yourself |
|---|---|---|
| 1 | Two coin games (leaving one coin, moving coins) | — |
| 2 | AbaBot and the 1-coin-left game | Choosing starting count and who goes first, Haru's tip |
| 3 | Working backward (game tree) | Win/lose table for 1–25 coins, AI judgment corner (does going first always win?) |
| 4 | Learning by playing itself (Q-learning) | Score table for 1–1000 rounds, 100 rounds vs. AbaBot |
| 5 | Moving coins — finding all moves (breadth-first search) | Moving directly, placement by move, strategy guide check |
| Showdown | AIs trained by Haru 10 rounds · Sia 100 rounds · Moa 1000 rounds vs. AbaBot | Predict, showdown |

Check: losing positions 1, 5, 9, 13, 17, 21, 25 · average wins vs. AbaBot (10 seeds) 10 rounds 16 / 100 rounds 90 / 300+ rounds 100 · 10 placements of moving coins, shortest 2 moves · the five-move solution in the search summary wastes a move at move 2 and is already gold-silver-gold-gold-gold by move 4.

The original game's art and character images were not used (only the rules are explained). Pixel-art prompt: `COVER_PROMPTS_ai_game_coin.md`

## ③ Daewohaehae 2 Dice — structure
| Step | Content | Try it yourself |
|---|---|---|
| 1 | Five-dice poker (three players, one re-roll), hand-ranking table | — |
| 2 | The three people at the table | Play against AbaBot and the Fruit Fly; Haru's tip (exact win probability) |
| 3 | Count all outcomes | Counting 7,776 outcomes, the AI judgment corner (is the hand ranking in order of rarity?) |
| 4 | Choosing which dice to re-roll (full enumeration) | Win probability for each keep choice in each situation |
| 5 | Estimate by rolling (Monte Carlo) | Rolling 10, 100, and 1,000 times each and comparing with the exact line |
| Showdown | Guess · 30 times · 300 times · count all outcomes | The same 200 games, expected win rate |

Check (fixed seed, 1,500 games, expected win rate): gut feeling 33.4% · 30 times 33.2% · 300 times 35.4% · counting every case 35.7%. First-roll hand category counts: 6·150·300·240·1,200·1,800·3,600·480 (straight < full house, no pair < one pair).

## ④ Daewohaehae 2 Blackjack — structure
| Step | Content | Try it yourself |
|---|---|---|
| 1 | Blackjack with only hit and stand (dealer stands on 17, infinite deck) | — |
| 2 | One hand against the dealer AbaBot | Haru's tip (two expected values) |
| 3 | Checking the dealer | Final-result distribution by dealer card |
| 4 | Expected-value table (Bellman) | Hit/stand table, AI verdict corner (always stand on 16?) |
| 5 | Play, then average (Monte Carlo learning, exploration starts) | Learn from 1,000, 10,000, and 100,000 games; compare with the answer table |
| Showdown | Imitating the dealer · never busting · the learned table | 20,000 hands of the same cards, cumulative-chip graph |

Check: busting chance when dealer shows 6 is 42.3% · best table average per hand −2.42%, dealer imitation −5.67%, never bust −9.07% · table learned from 100,000 games matches the answer in 192/200 (average over 5 seeds).

## ⑤ Slime Race — structure
| Step | Content | Try it yourself |
|---|---|---|
| 1 | Lab slime racetrack (5 slimes, status, fixed payouts), multi-armed bandit problem | — |
| 2 | Cheer yourself | Race screen, Haru's record sheet |
| 3 | Exploration and exploitation (ε-greedy) | ε 0 · 0.1 · 0.3, reveal true shares, AI verdict corner (only the popular slime?) |
| 4 | Bonus for uncertainty (UCB) | Three methods × 20 times × 1,000 runs |
| 5 | Choose by looking at the status (contextual bandit) | Average over 15 cases (slime × status) |
| Showdown | Only Malang · ε-greedy · status-aware | Cookie balance graph over the same 1,000 runs |

Check (200,000 runs): returned share Mallang 0.83 · Mongle 1.06 (the only one above 1) · found Mongle in 1,000 runs UCB 14/20, ε-greedy 9/20, no exploring 4/20 · cookie balance state-watching +202, Mallang only −157.

The original game's art and characters (③④ KOEI's 'Daewohaehae 2', ⑤ NCSOFT's 'Lineage' slimes and NPCs) were not used (only the rules and framework are explained, with practice chips and cookies instead of money). The art is pixel art made with Genspark (cover, backgrounds, sprites, result scenes, converted to WebP with `build/import_art.py`). Art prompts: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## Revision notes
- v1.7 (2026-11-27): ③④⑤ pixel art added — cover and contents thumbnails, dice table and dice art, blackjack card table, dealer AbaBot expressions, card backs, slime racetrack (lanes and finish line laid out to match the art), five slimes (including jumping frames), result scenes for the three games (result covers in build/game.js). Tidied the table layout for phone screens. The ticket-booth art is on hold due to a grid-pattern problem.
- v1.6 (2026-11-27): added ③ Daewohaehae 2 Dice · ④ Daewohaehae 2 Blackjack · ⑤ Slime Race (reinforcement learning), contents cards for 3 games (the maze is ⑥, in preparation), sound effects (dice, cards, slime, start), shared build/game.js · game.css · kgcommon.py, checks code/check_dice · blackjack · slime.js, three Genspark art prompts. Placeholder covers switch automatically when the art arrives.
- v1.5 (2026-11-22): plain-language edition (ai-lab-extend) — the six assistant formula boxes in ① and ② are rewritten in the order 'say it in words → see it as a picture → try the numbers → write the formula (collapsed)'. Formulas shown directly on screen: ① 36 → 3 places, ② 23 → 2 places (excluding the board-size notes, code/formula_count.py). The calculations in the 30-second review and bowl steps were turned into words. Quiz count and knowledge-index node count unchanged.
- v1.4 (2026-11-21): sound effects added (build/sfx.js, generated with Web Audio, no audio files) — ② coin clink, AbaBot thinking/panic, coin slide, success, victory fanfare, dramatic game over; ① number placement, rule-violation buzzer, completion fanfare, race results. Sound on/off button (remembered in the browser).
- v1.3 (2026-11-21): ② Added pixel art to the coin game — cover, the one-coin-left game screen (harbor tavern, AbaBot, dialogue box, choosing Haru/Sia/Moa as player, result scene), the coin-moving table screen (gold and silver coins sliding), and the index card thumbnail.
- v1.2 (2026-11-21): ① Added pixel-art Sudoku cover and two scenes (making a bowl, the race) and replaced the index card thumbnail.
- v1.1 (2026-11-21): ② Added the Age of Sail 4 coin game; moved ③ Maze (in preparation) in the index; added a ② link at the end of ①. Moved the shared commentary box style into build/page.css.
- v1.0 (2026-11-21): Series index and the first release of ① Sudoku.

---

<a id="zh"></a>

# 用 AI 玩游戏系列

这是一个实验室讲解系列：实验室成员 Haru、Sia、Moa 作为玩家亲自试玩游戏，并跟着看 AI 如何玩同一个游戏。

- 系列目录：https://adminmrobo.github.io/ai_game_lab/index.zh.html
- 作者：安尚善（(株)M-Robo CEO） · [作者介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 篇 | 游戏 | 主题 | 页面 |
|---|---|---|---|
| ① | 数独 | AI 是怎样解数独的？— 能量模型（造碗、滚球） | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | 大航海时代 4 硬币游戏 | AI 怎样找到必胜法？— 从后往前推（博弈树）、自己下棋学习（Q 学习）、找出所有走法（广度优先搜索） | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | 大航海时代 2 骰子 | AI 怎样用概率做选择？— 数完所有情况（组合数）、掷着估计（蒙特卡洛） | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | 大航海时代 2 二十一点 | AI 怎样决定要不要拿牌？— 看庄家、期望值表（贝尔曼）、玩过后取平均（蒙特卡洛学习） | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | 史莱姆赛跑（改编自天堂史莱姆赛场） | 强化学习怎样学习未知的概率？— 探索与利用（ε-贪心）、给奖励（UCB）、看状态再选（上下文赌博机） | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | 迷宫 | 筹备中 | — |

## 语言

本系列有韩文原版和 6 种外文版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记在浏览器中。
- 自动切换：首次进入韩文页面时，如果浏览器语言是支持的语言，会切换到对应语言版。若通过译文网址进入，则直接打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 文件夹
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## 构建与校验
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
Các số `@@tên@@` trong phần ③~⑤ được điền từ `nums.json` do script kiểm tra ghi lại. Khi đặt ảnh bìa `<게임>/img/<게임>_cover.webp` (+`_960`), bản dựng sẽ thay ảnh bìa tạm và ảnh thu nhỏ mục lục bằng ảnh thật.
Khi thêm một trò chơi mới, đặt bản gốc vào `build/<게임>/` rồi cập nhật đồng thời danh sách `GAMES` trong `build/build.js` và thẻ tương ứng trong `build/series/index.src.html`.

## ① 数独 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 数独是怎样的游戏 | 4×4 练习板，9×9 简单·普通 |
| 2 | 数罚分 | 罚分放大镜 |
| 3 | 做成碗的形状 | 把 2～6 个空格的所有答案按罚分高度排成碗 |
| 4 | 为什么叫“能量” | 放球试试 |
| 5 | 造碗（学习） | 学习罚分表 |
| 6 | 滚球（推理） | 调节摇晃，AI 判断角 |
| 赛跑 | Haru 0 · Sia 0.45 · Moa 0.9 | 预测、赛跑、各跑 10 局看看 |

基础论文：Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

校验（固定种子 40 局）：Haru 40 局全部困在小洼地 · Sia 40/40 成功（平均 959 步） · Moa 0/40

## ② 大航海时代 4 硬币游戏 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 两种硬币游戏（留下 1 枚硬币·移动硬币） | — |
| 2 | 算盘宝与留下 1 枚硬币 | 设定起始数量、选择先手，Haru 的提示 |
| 3 | 从后往前推（博弈树） | 1～25 枚的胜负表，AI 判断角（先手一定有利？） |
| 4 | 自己下棋学习（Q 学习） | 1～1000 局的得分表，与算盘宝下 100 局 |
| 5 | 移动硬币 — 找出所有走法（广度优先搜索） | 亲手移动、各走法的布局、攻略文章校验 |
| 对决 | 用 Haru 10 局·Sia 100 局·Moa 1000 局培养的 AI 对战算盘宝 | 预测、对决 |

校验：输的位置 1, 5, 9, 13, 17, 21, 25 · 与算盘宝对战的平均胜利（10 个种子）10 局 16 / 100 局 90 / 300 局以上 100 · 移动硬币布局 10 种，最短 2 步 · 搜索摘要中的五步解法中第 2 步是废棋，第 4 步已经是银银金金金。

没有使用原作游戏的画面和人物图（只说明规则）。像素画提示词：`COVER_PROMPTS_ai_game_coin.md`

## ③ 大航海时代 2 骰子 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 五颗骰子扑克（三位玩家，可重掷一次），牌型表 | — |
| 2 | 酒馆桌上的三个人 | 与算盘宝和果蝇对战，Haru 的提示（精确获胜概率） |
| 3 | 数完所有情况 | 数出7,776种，AI判断角（牌型按珍贵顺序？） |
| 4 | 选择重掷的骰子（完全枚举） | 各局面保留时的获胜概率 |
| 5 | 掷着估计（蒙特卡洛） | 各掷10·100·1,000次与正确线比较 |
| 对决 | 感觉 · 30 次 · 300 次 · 数完所有情况 | 同样 200 局，期望胜率 |

验算（固定种子1,500局，期望胜率）：凭感觉33.4% · 30次33.2% · 300次35.4% · 全部计数35.7%。首掷牌型情况数 6·150·300·240·1,200·1,800·3,600·480（顺子 < 葫芦，无对子 < 一对）。

## ④ 大航海时代 2 二十一点 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 只有要牌与停牌的二十一点（庄家 17 停牌，无限牌组） | — |
| 2 | 与庄家算盘宝玩一局 | Haru 的提示（两种期望值） |
| 3 | 看庄家 | 各庄家明牌下的最终结果分布 |
| 4 | 期望值表（贝尔曼） | 要牌·停牌表，AI 判断角（16 点一定停牌？） |
| 5 | 玩过后取平均（蒙特卡洛学习，开始探索） | 学习 1 千、1 万、10 万局，与正确答案表比较 |
| 对决 | 模仿庄家 · 绝不爆牌 · 学会的表 | 同样 2 万局，累计筹码图 |

校验：庄家明牌 6 时爆牌概率 42.3% · 每局平均最好的表 −2.42%，模仿庄家 −5.67%，绝不爆牌 −9.07% · 10 万局学习的表与正确答案一致 192/200（5 个种子平均）。

## ⑤ 史莱姆赛跑 — 结构
| 步骤 | 内容 | 亲自试玩 |
|---|---|---|
| 1 | 研究室史莱姆赛场（5 只、状态、固定赔率），多臂老虎机问题 | — |
| 2 | 亲自加油 | 比赛画面，Haru 的记录表 |
| 3 | 探索与利用（ε-贪心） | ε 0·0.1·0.3，打开真实份额，AI 判断角（只选人气最高的？） |
| 4 | 给奖励（UCB） | 三种方法 × 20次 × 1,000场比赛 |
| 5 | 看状态再选（上下文赌博机） | （史莱姆 × 状态）15 种的平均 |
| 对决 | 只选 Mallang · ε-贪心 · 看状态选择 | 同一1,000场比赛，饼干收支图 |

验算（20万场比赛）：返还份额 软糖 0.83 · 萌萌 1.06（唯一超过1）· 1,000次找到萌萌 UCB 14/20，ε-贪心 9/20，无探索 4/20 · 饼干收支 看状态 +202，软糖只押 −157。

没有使用原作游戏的画面和人物（③④ KOEI《大航海时代 2》，⑤ NC SOFT《天堂》的史莱姆和 NPC）（只说明规则与框架，用练习筹码与饼干代替金钱）。画面是用 Genspark 制作的像素画（封面·背景·精灵·结果场景，通过 `build/import_art.py` 转换为 WebP），画面提示词：`COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## 修改内容
- v1.7（2026-11-27）：③·④·⑤ 加入像素画——封面与目录缩略图，骰子桌与骰子图，二十一点牌桌·庄家算盘宝表情·牌背，史莱姆赛场（按画面调整赛道和终点线位置）·五只史莱姆（含跳跃画面），三篇结果场景（build/game.js 的结果遮罩）。整理手机屏幕的桌面布局。售票处画面因网格图案问题暂缓。
- v1.6（2026-11-27）：新增 ③ 大航海时代 2 骰子 · ④ 大航海时代 2 二十一点 · ⑤ 史莱姆赛跑（强化学习），目录卡片增至 3 张（迷宫为 ⑥ 筹备中），音效（骰子、卡牌、史莱姆、起跑），公共 build/game.js·game.css·kgcommon.py，校验 code/check_dice·blackjack·slime.js，Genspark 画面提示词 3 份。临时封面在画面完成后自动切换。
- v1.5（2026-11-22）：简易讲解版（ai-lab-extend）——①·② 助手公式框 6 个改为“用话说 → 用图看 → 用数字试一次 → 用公式写（可折叠）”的顺序。屏幕上直接显示的公式 ① 36→3 处，② 23→2 处（不含棋盘大小标记，code/formula_count.py）。把 30 秒复习和碗的步骤中的计算式改为文字描述。测验题数和知识索引节点数不变。
- v1.4（2026-11-21）：加入音效（build/sfx.js，无需音频文件，用 Web Audio 生成）——② 硬币叮当、算盘宝思考/慌张、硬币滑动、成功、胜利号角，以及悲壮的游戏结束音；① 放置数字音、违规蜂鸣、完成号角、赛跑结果音。加入音效开/关按钮（记在浏览器中）。
- v1.3 (2026-11-21):② 硬币游戏像素画已加入——封面、一枚硬币留存游戏画面（港口酒馆、算盘宝、对话窗口、玩家哈鲁/西娅/茉雅选择、结果场景）、硬币移动桌面画面（金币、银币滑动移动），以及目录卡片缩略图。
- v1.2 (2026-11-21):① 数独像素画封面及场景两张（做碗、蕾丝）已加入，目录卡片缩略图已更换。
- v1.1 (2026-11-21):② 大航海时代4硬币游戏已加入；目录③迷宫（准备中）已移动；①整理结尾添加了②的链接。公共解说框样式已分离至 build/page.css。
- v1.0 (2026-11-21):系列目录及①数独首次公开。

---

<a id="ja"></a>

# AIで解くゲームシリーズ

研究室の仲間ハル・シア・モアがプレイヤーになってゲームを実際に解き、AIが同じゲームをどう解くかを追いかける研究室解説シリーズです。

- シリーズ目次: https://adminmrobo.github.io/ai_game_lab/index.ja.html
- 執筆: アン・サンソン (株式会社M-Robo 代表) · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| 編 | ゲーム | 主題 | ページ |
|---|---|---|---|
| ① | スドク | AIはスドクをどう解くのか？ — エネルギーモデル(器づくり・ボール転がし) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | 大航海時代4 コインゲーム | AIは必勝法をどう見つけるのか？ — 後ろから考える(ゲーム木)・自分で打ちながら学ぶ(Q学習)・すべての手を探す(幅優先探索) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | 大航海時代2 ダイス | AIは確率でどう選ぶのか？ — すべての場合を数える(場合の数)・転がして見当をつける(モンテカルロ) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | 大航海時代2 ブラックジャック | AIはカードを引くか止めるかをどう決めるのか？ — ディーラーを見抜く・期待値表(ベルマン)・やってみて平均を取る(モンテカルロ学習) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | スライムレース(リネージュのスライム競争場をアレンジ) | 強化学習は知らない確率をどう学ぶのか？ — 探索と活用(ε-greedy)・おまけをあげる(UCB)・状態を見て選ぶ(文脈バンディット) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | 迷路 | 準備中 | — |

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合にその言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## フォルダ
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## ビルドと検算
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
Các số `@@tên@@` trong phần ③~⑤ được điền từ `nums.json` do script kiểm tra ghi lại. Khi đặt ảnh bìa `<게임>/img/<게임>_cover.webp` (+`_960`), bản dựng sẽ thay ảnh bìa tạm và ảnh thu nhỏ mục lục bằng ảnh thật.
Khi thêm một trò chơi mới, đặt bản gốc vào `build/<게임>/` rồi cập nhật đồng thời danh sách `GAMES` trong `build/build.js` và thẻ tương ứng trong `build/series/index.src.html`.

## ① スドク — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | スドクはどんなゲームか | 4×4の練習盤、9×9の易しい・普通 |
| 2 | ペナルティを数える | ペナルティの虫眼鏡 |
| 3 | 器の形にする | 空きマス2〜6個の盤のすべての答えを、ペナルティの高さで立てる |
| 4 | なぜ「エネルギー」なのか | ボールを置いてみる |
| 5 | 器づくり(学習) | ペナルティ表を学ぶ |
| 6 | ボール転がし(推論) | 揺らしの調整、AI判断コーナー |
| レース | ハル 0 · シア 0.45 · モア 0.9 | 予測、レース、10回ずつ回してみる |

元の論文: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

検算(種を固定した40回): ハル 40回すべて小さな窪みに閉じ込め · シア 40/40成功(平均959歩) · モア 0/40

## ② 大航海時代4 コインゲーム — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | コインゲーム2種類(コインを1枚残す・コインを動かす) | — |
| 2 | 主判ボットとコインを1枚残す | 開始枚数・先攻の選び方、ハルのヒント |
| 3 | 後ろから考える(ゲーム木) | 1〜25枚の勝敗表、AI判断コーナー(先攻は必ず有利?) |
| 4 | 自分で打ちながら学ぶ(Q学習) | 点数表1〜1000回、主判ボットと100回 |
| 5 | コインを動かす — すべての手を探す(幅優先探索) | 自分で動かす、手ごとの配置、攻略記事の検算 |
| 対決 | ハル10回 · シア100回 · モア1000回で育てたAI 対 主判ボット | 予測、対決 |

検算: 負ける位置 1, 5, 9, 13, 17, 21, 25 · 主判ボット相手の平均勝利(種10個) 10回16 / 100回90 / 300回以上100 · コインを動かす配置10通り、最短2手 · 検索要約の5手の解説は2手目が無駄手、4手目で既に銀銀金金金。

原作ゲームの絵・人物絵は使っていません(ルールのみ説明)。ピクセルアートの指示文: `COVER_PROMPTS_ai_game_coin.md`

## ③ 大航海時代2 ダイス — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | サイコロ5個のポーカー(3人、1回振り直し)、役の表 | — |
| 2 | 酒場のテーブルの3人 | 主判ボット・ショウジョウバエ研究員と対戦、ハルのヒント(正確な勝率) |
| 3 | すべての場合を数える | 7,776通りを数える、AI判断コーナー(役は貴重な順?) |
| 4 | 振り直すサイコロを選ぶ(完全列挙) | 場面ごとに残すたびの勝率 |
| 5 | 転がして見当をつける(モンテカルロ) | 10・100・1,000回ずつ転がし、正解の線と比べる |
| 対決 | 勘 · 30回 · 300回 · すべての場合を数える | 同じ200戦、期待勝率 |

検算(種を固定した1,500戦、期待勝率): 勘 33.4% · 30回 33.2% · 300回 35.4% · すべての場合を数える 35.7%。最初の振りの役の場合の数 6・150・300・240・1,200・1,800・3,600・480(ストレート < フルハウス、ノーペア < ワンペア)。

## ④ 大航海時代2 ブラックジャック — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | 引く・止めるだけのブラックジャック(ディーラーは17で止まる、無限デッキ) | — |
| 2 | ディーラーの主判ボットと1ゲーム | ハルのヒント(二つの期待値) |
| 3 | ディーラーを見抜く | ディーラーのカードごとの最終結果の分布 |
| 4 | 期待値表(ベルマン) | 引く・止める表、AI判断コーナー(16なら必ず止める?) |
| 5 | やってみて平均を取る(モンテカルロ学習、探索スタート) | 1千・1万・10万ゲームの学習、正解の表と比べる |
| 対決 | ディーラーのまね · 絶対にバーストしない · 覚えた表 | 同じカード2万ゲーム、累積チップのグラフ |

検算: ディーラー6のときバーストする確率 42.3% · 1ゲームあたりの平均が最も良い表 −2.42%、ディーラーのまね −5.67%、バーストしない −9.07% · 10万ゲーム学習の表の正解一致 192/200(種5個の平均)。

## ⑤ スライムレース — 構成
| 段階 | 内容 | 自分で解いてみる |
|---|---|---|
| 1 | 研究室のスライム競争場(5匹、状態、固定オッズ)、多腕スロットマシンの問題 | — |
| 2 | 自分で応援する | レースの画面、ハルの記録表 |
| 3 | 探索と活用(ε-greedy) | ε 0・0.1・0.3、本当の取り分を開いてみる、AI判断コーナー(人気のスライムだけ?) |
| 4 | おまけをあげる(UCB) | 3つの方法 × 20回 × 1,000回のレース |
| 5 | 状態を見て選ぶ(文脈バンディット) | (スライム × 状態)15通りの平均 |
| 対決 | モンモンだけ · ε-greedy · 状態を見て | 同じ1,000回のレース、クッキーの収支グラフ |

検算(20万回のレース): 返ってくる取り分 モンモン 0.83 · モンゴ 1.06(唯一1を超える) · 1,000回でモンゴを見つけた率 UCB 14/20、ε-greedy 9/20、探索なし 4/20 · クッキーの収支 状態を見る +202、モンモンだけ −157。

原作ゲームの絵・人物(③④ KOEI『大航海時代2』、⑤ NCSOFT『リネージュ』のスライムとNPC)は使っていません(ルールや枠組みのみ説明、お金の代わりに練習チップ・クッキー)。絵はGensparkで作ったピクセルアート(表紙・背景・スプライト・結果の場面、`build/import_art.py`でWebP変換)、絵の指示文: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## 修正内容
- v1.7 (2026-11-27): ③・④・⑤ のピクセルアートを反映 — 表紙・目次サムネイル、ダイスのテーブルとサイコロの絵、ブラックジャックのカードのテーブル・ディーラー主判ボットの表情・カードの裏面、スライム競争場(絵に合わせてレーン・ゴールラインを配置)・スライム5匹(跳ねる絵を含む)、3編の結果の場面(build/game.jsの結果の覆い)。スマホ画面のテーブル配置を整理。窓口の絵は格子模様の問題で保留。
- v1.6 (2026-11-27): ③ 大航海時代2 ダイス · ④ 大航海時代2 ブラックジャック · ⑤ スライムレース(強化学習) を追加、目次カード3枚(迷路は⑥ 準備中)、効果音(サイコロ・カード・スライム・スタート)、共通の build/game.js · game.css · kgcommon.py、検算 code/check_dice・blackjack・slime.js、Gensparkの絵の指示文3種。仮の表紙は絵が来たら自動で切り替わる。
- v1.5 (2026-11-22): やさしい説明版(ai-lab-extend) — ①・② 助手の数式箱6つを「言葉で言うと → 図で見る → 数字で一度 → 式で書くと(折りたたみ)」の順に書き直し。画面にすぐ見える数式表示 ① 36→3か所、② 23→2か所(盤の大きさの表記を除く、code/formula_count.py)。30秒復習・器の段階の計算式を言葉に変えた。クイズ数・知識索引のノード数はそのまま。
- v1.4 (2026-11-21): 効果音を追加(build/sfx.js、音源ファイルなしでWeb Audioにより生成) — ② コインのチャリン・主判ボットの考え中/動揺・コインのすべり・成功・勝利のファンファーレ・無残なゲームオーバー、① 数字を置く音・ルール違反のブザー・完成のファンファーレ・レースの結果。効果音のオン/オフボタン(ブラウザに記憶)。
- v1.3 (2026-11-21): ② コインゲームのピクセルアート反映 — 表紙、1枚残しゲームの画面（港の酒場・アバボット・会話ウィンドウ・プレイヤーのハル／シア／モア選択・結果場面）、コイン移動テーブルの画面（金貨・銀貨がすべって移動）、目次カードのサムネイル。
- v1.2 (2026-11-21): ① 数独のピクセルアート表紙・場面2枚（器づくり、レース）を反映、目次カードのサムネイルを差し替え。
- v1.1 (2026-11-21): ② 大航海時代4のコインゲームを追加、目次 ③ 迷路（準備中）へ移動、① 整理の最後に ② へのリンク。共通の解説ボックスのスタイルを build/page.css に分離。
- v1.0 (2026-11-21): シリーズの目次と ① 数独の初公開。

---

<a id="uz"></a>

# AI bilan oʻynab oʻrganing seriyasi

Laboratoriya a’zolari Haru, Sia va Moa o‘yinchi sifatida o‘yinni o‘zlari yechadi, sun’iy intellekt xuddi shu o‘yinni qanday yechishini kuzatadi — laboratoriya sharhi seriyasi.

- Seriya mundarijasi: https://adminmrobo.github.io/ai_game_lab/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Qism | O‘yin | Mavzu | Sahifa |
|---|---|---|---|
| ① | Sudoku | Sun’iy intellekt sudokuni qanday yechadi? — Energiya modeli (idish yasash · to‘p dumalatish) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | Dengiz asri 4 tanga o‘yini | Sun’iy intellekt g‘alaba yo‘lini qanday topadi? — Orqadan hisoblash (o‘yin daraxti) · o‘zini o‘zi o‘ynab o‘rganish (Q-o‘rganish) · barcha yurishlarni topish (kenglik bo‘yicha qidirish) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | Dengiz asri 2 zar o‘yini | Sun’iy intellekt ehtimollikni qanday tanlaydi? — barcha holatlarni sanash (kombinatorika) · tashlab baholash (Monte-Karlo) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | Dengiz asri 2 blekjek | Sun’iy intellekt olish yoki to‘xtashni qanday hal qiladi? — dilerni hisoblash · qiymatlar jadvali (Bellman) · o‘ynab o‘rtacha olish (Monte-Karlo o‘rganish) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | Shilimshiq poygasi (Lineage shilimshiq poyga maydonidan moslashtirilgan) | Mustahkamlovchi o‘rganish noma’lum ehtimollikni qanday o‘rganadi? — izlash va foydalanish (ε-ochko‘z) · bonus berish (UCB) · holatga qarab tanlash (kontekstli bandit) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | Labirint | Tayyorlanmoqda | — |

## Til

Bu seriya asl koreys nusxasi va 6 ta tilda ko‘rinishi mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro‘yxati yoki pastki o‘ng burchakdagi 🌐 belgidan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o‘tish: koreys sahifasiga birinchi marta kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, shu tildagi nusxaga o‘tiladi. Tarjima manzili orqali kirsangiz, o‘sha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, shu tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Papka
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## Yig‘ish va tekshirish
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
Các số `@@tên@@` trong phần ③~⑤ được điền từ `nums.json` do script kiểm tra ghi lại. Khi đặt ảnh bìa `<게임>/img/<게임>_cover.webp` (+`_960`), bản dựng sẽ thay ảnh bìa tạm và ảnh thu nhỏ mục lục bằng ảnh thật.
Khi thêm một trò chơi mới, đặt bản gốc vào `build/<게임>/` rồi cập nhật đồng thời danh sách `GAMES` trong `build/build.js` và thẻ tương ứng trong `build/series/index.src.html`.

## ① Sudoku — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Sudoku qanday o‘yin | 4×4 mashq taxtasi, 9×9 oson va o‘rta |
| 2 | Jarimalarni sanash | Jarima ko‘zoynagi |
| 3 | Idish shaklida yasash | 2–6 bo‘sh joyli taxtaning barcha javoblarini jarima balandligida qurish |
| 4 | Nega "energiya" | To‘p qo‘yib ko‘ring |
| 5 | Idish yasash (o‘rganish) | Jarimalar jadvalini o‘rganish |
| 6 | To‘p dumalatish (xulosa) | Silkitishni sozlash, AI qaror burchagi |
| Poyga | Haru 0 · Sia 0,45 · Moa 0,9 | Bashorat, poyga, 10 martadan aylantirib ko‘rish |

Asosiy maqola: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

Tekshiruv (urug‘ qotirilgan 40 o‘yin): Haru 40 tasi kichik chuqurchada qoldi · Sia 40/40 muvaffaqiyat (o‘rtacha 959 qadam) · Moa 0/40

## ② Dengiz asri 4 tanga o‘yini — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Tanga o‘yinining ikki turi (1 tanga qoldirish · tanga ko‘chirish) | — |
| 2 | Ajdarbot va 1 tangani qoldirish | Boshlang‘ich sonini va birinchi yurishni tanlash, Haruning maslahati |
| 3 | Orqadan hisoblash (o‘yin daraxti) | 1–25 tanga g‘alaba/mag‘lubiyat jadvali, AI qaror burchagi (birinchi yurish doim foydalimi?) |
| 4 | O‘zini o‘ynab o‘rganish (Q-o‘rganish) | 1–1000 o‘yin ball jadvali, Ababot bilan 100 o‘yin |
| 5 | Tanga ko‘chirish — barcha yurishlarni topish (kenglik bo‘yicha qidirish) | Qo‘lda ko‘chirish, har yurishning joylashuvi, maqola tekshiruvi |
| Duel | Haru 10 o‘yin · Sia 100 o‘yin · Moa 1000 o‘yin bilan o‘rgatilgan AI va Ababot | Bashorat, duel |

Tekshiruv: yutqazadigan joylar 1, 5, 9, 13, 17, 21, 25 · Ababotga qarshi o‘rtacha g‘alaba (10 urug‘) 10 o‘yin 16 / 100 o‘yin 90 / 300 va undan ko‘p 100 · tanga ko‘chirish 10 xil joylashuv, eng qisqa 2 yurish · qidiruv xulosasidagi besh yurish yechimi 2-yurishda behuda, 4-yurishda oltin-oltin-oltin-kumush-kumush allaqachon.

Asl o‘yin rasmlari va qahramon rasmlari ishlatilmagan (faqat qoidalar tushuntirilgan). Piksel-art ko‘rsatma: `COVER_PROMPTS_ai_game_coin.md`

## ③ Dengiz asri 2 zar o‘yini — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Besh zarli poker (uch kishi, bir marta qayta tashlash), hadlar jadvali | — |
| 2 | Port stolidagi uch kishi | Ababot va chivinlar bilan o‘yin, Haruning maslahati (aniq g‘alaba ehtimoli) |
| 3 | Barcha holatlarni sanash | 7 776 ta holatni sanash, AI hukm burchagi (kombinatsiyalar qadri?) |
| 4 | Qayta tashlanadigan zarlarni tanlash (to‘liq sanash) | Har bir qoldirish holatining g‘alaba ehtimoli |
| 5 | Tashlab baholash (Monte-Karlo) | 10·100·1 000 marta tashlab, toʻgʻri chiziq bilan solishtirish |
| Duel | His · 30 marta · 300 marta · barcha holatlarni sanash | Bir xil 200 o‘yin, kutilgan g‘alaba foizi |

Tekshiruv (urugʻ belgilangan 1 500 oʻyin, kutilgan gʻalaba ulushi): sezgi 33,4% · 30 marta 33,2% · 300 marta 35,4% · hamma holatni sanash 35,7%. Birinchi tashlash kombinatsiyalari soni 6·150·300·240·1 200·1 800·3 600·480 (strit < fulhaus, yuqori juftlik < juftlik).

## ④ Dengiz asri 2 blekjek — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Faqat olish va to‘xtash bilan blekjek (diler 17da to‘xtaydi, cheksiz deck) | — |
| 2 | Diler AbaBot bilan bir oʻyin | Haruning maslahati (ikki kutilgan qiymat) |
| 3 | Dilerni hisoblash | Diler kartasiga qarab yakuniy natijalar taqsimoti |
| 4 | Qiymatlar jadvali (Bellman) | Olish/to‘xtash jadvali, AI qaror burchagi (16 bo‘lsa doim to‘xtashmi?) |
| 5 | O‘ynab o‘rtacha olish (Monte-Karlo o‘rganish, izlashni boshlash) | 1ming · 10ming · 100ming o‘yin o‘rganish, to‘g‘ri jadval bilan solishtirish |
| Duel | Dilerga taqlid · hech qachon ortiqcha ketmaslik · o‘rgangan jadval | Bir xil 20 000 o‘yin, yig‘ilgan chip grafigi |

Tekshiruv: diler 6 bo‘lganda ortiqcha ketish ehtimoli 42,3% · bir o‘yin o‘rtacha eng yaxshi jadval −2,42%, diler taqlidi −5,67%, ortiqcha ketmaslik −9,07% · 100 ming o‘yin o‘rgangan jadval to‘g‘ri javobi 192/200 (5 urug‘ o‘rtachasi).

## ⑤ Shilimshiq poygasi — tarkib
| Bosqich | Mazmun | O‘zingiz yeching |
|---|---|---|
| 1 | Laboratoriya shilimshiq poyga maydoni (5 shilimshiq, holat, belgilangan koeffitsiyent), ko‘p yo‘lli slot masalasi | — |
| 2 | Oʻzingiz qoʻllab-quvvatlang | Poyga ekrani, Haruning yozuv jadvali |
| 3 | Izlash va foydalanish (ε-ochko‘z) | ε 0 · 0,1 · 0,3, haqiqiy ulushni ochish, AI qaror burchagi (faqat mashhur shilimshiqmi?) |
| 4 | Bonus berish (UCB) | Uch usul × 20 marta × 1 000 poyga |
| 5 | Holatga qarab tanlash (kontekstli bandit) | (shilimshiq × holat) 15 xil o‘rtacha |
| Duel | Faqat Yumshoq · ε-ochko‘z · holatga qarab | Bir xil 1 000 poyga, kuki balansi grafigi |

Tekshiruv (200 000 poyga): qaytariladigan ulush Yumshoq 0,83 · Moʻngʻiloy 1,06 (yagona 1 dan katta) · 1 000 poyada Moʻngʻiloyni topish UCB 14/20, ε-ochgʻgʻ 9/20, tajribasiz 4/20 · kuki balansi holatni koʻrish +202, faqat Yumshoq −157.

Asl o‘yin rasmlari va qahramonlari (③④ KOEI «Dengiz asri 2», ⑤ NCsoft «Lineage» shilimshiqlari va NPClari) ishlatilmagan (faqat qoidalar va shakl tushuntirilgan, pul o‘rniga o‘quv chiplari va kukilar). Rasmlar Genspark bilan yaratilgan piksel-art (muqova, fon, sprite, natija sahnalari, `build/import_art.py` bilan WebP), rasm ko‘rsatmalari: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## Tuzatilgan joylar
- v1.7 (2026-11-27): ③·④·⑤ piksel-art joriy etildi — muqova va mundarija miniatyuralari, zar stoli va zar rasmlari, blekjek kartalar stoli, diler Ababot ifodasi va karta orqasi, shilimshiq poyga maydoni (rasmga mos yo‘laklar va finish chizig‘i), besh shilimshiq (sakrash rasmi bilan), uchala o‘yin natija sahnalari (build/game.js dagi natija qopqog‘i). Telefon ekranida stol joylashuvi tartibga keltirildi. Kassa rasmi to‘r naqshli muammo tufayli kechiktirildi.
- v1.6 (2026-11-27): ③ Dengiz asri 2 zar o‘yini · ④ Dengiz asri 2 blekjek · ⑤ Shilimshiq poygasi (kuchaytirilgan o‘rganish) qo‘shildi, mundarijada 3 karta (labirint ⑥ tayyorlanmoqda), ovoz effektlari (zar, karta, shilimshiq, start), umumiy build/game.js · game.css · kgcommon.py, tekshiruv code/check_dice · blackjack · slime.js, Genspark rasm ko‘rsatmalari 3 ta. Vaqtinchalik muqova rasm tayyor bo‘lganda avtomatik almashadi.
- v1.5 (2026-11-22): oson tushuntirish varianti (ai-lab-extend) — ①·② da yordamchi formula qutilari 6 ta qayta yozildi: 'so‘z bilan → rasmda ko‘rish → raqam bilan bir marta → formula bilan yozish (yig‘iladi)' tartibida. Ekranda ko‘rinadigan formulalar ①: 36→3 joy, ②: 23→2 joy (taxta o‘lchami yozuvi bundan mustasno, code/formula_count.py). 30 soniyalik takrorlash va idish bosqichidagi hisoblash formulalari so‘z bilan almashtirildi. Savollar soni va bilim indeksi tugunlari o‘zgarmadi.
- v1.4 (2026-11-21): ovoz effektlari qo‘shildi (build/sfx.js, audio fayl yo‘q, Web Audio bilan yaratilgan) — ② tanga jiringlashi, Ababot fikrlashi/xavotiri, tanga sirpanishi, muvaffaqiyat, g‘alaba fanfari, achchiq mag‘lubiyat; ① raqam qo‘yish, qoida buzilishi signali, to‘liq yechim fanfari, poyga natijasi. Ovozni yoqish/o‘chirish tugmasi (brauzerda eslab qolinadi).
- v1.3 (2026-11-21): ② Qirqqa o'yin piksel-san'ati qo'shildi — muqova, bitta tanga qoldirish o'yini ekrani (portdagi meyxona, AbaBot, muloqot oynasi, o'yinchi tanlash — Haru/Sia/Moa — va natija sahnasi), tangalarni ko'chirish stoli ekrani (oltin va kumush tangalar siljiydi), mundarija kartasi miniatyurasi.
- v1.2 (2026-11-21): ① Sudoku piksel-san'atli muqova va 2 ta sahna (idish yasash, poyga) qo'shildi; mundarija kartasi miniatyurasi almashtirildi.
- v1.1 (2026-11-21): ② Buyuk dengiz sayohati 4 tanga o'yini qo'shildi; mundarija ③ labirintga (tayyorlanmoqda) ko'chirildi; ① oxiriga ② ga havola qo'shildi. Umumiy izoh qutisi uslubi build/page.css ga ajratildi.
- v1.0 (2026-11-21): Seriya mundarijasi va ① Sudoku birinchi marta ochildi.

---

<a id="ru"></a>

# Серия «Игры с ИИ»

В этой серии научная лаборатория: Ха-ру, Сия и Моа играют в игры сами, а затем показываются, как ИИ играет в ту же игру.

- Оглавление серии: https://adminmrobo.github.io/ai_game_lab/index.ru.html
- Автор: Ан Сансун (генеральный директор M-Robo) · [о авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Выпуск | Игра | Тема | Страница |
|---|---|---|---|
| ① | Судоку | Как ИИ решает судоку? — модель энергии (лепка чаши · катание шарика) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | Монетная игра из «Пиратов Великой эпохи 4» | Как ИИ находит выигрышную стратегию? — рассуждение с конца (дерево игры) · обучение через самоигру (Q-обучение) · перебор всех ходов (поиск в ширину) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | Кости из «Пиратов Великой эпохи 2» | Как ИИ выбирает по вероятности? — подсчёт всех случаев · прикидка броском (Монте-Карло) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | Блэкджек из «Пиратов Великой эпохи 2» | Как ИИ решает, брать карту или нет? — анализ дилера · таблица ожидаемых значений (Беллман) · обучение на опыте (Монте-Карло) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | Гонка слаймов (адаптация трассы слаймов из «Lineage») | Как обучение с подкреплением учится неизвестным вероятностям? — исследование и использование (ε-жадность) · бонус за неизвестное (UCB) · выбор по состоянию (контекстный бандит) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | Лабиринт | В разработке | — |

## Язык

Эта серия доступна на корейском оригинале и на шести иностранных языках.

- Как выбрать: в меню наверху выберите язык в 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Адрес переводной версии открывается без перехода.
- Добавьте `?lang=en`, как в примере, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Папка
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## Сборка и проверка
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
Các số `@@tên@@` trong phần ③~⑤ được điền từ `nums.json` do script kiểm tra ghi lại. Khi đặt ảnh bìa `<게임>/img/<게임>_cover.webp` (+`_960`), bản dựng sẽ thay ảnh bìa tạm và ảnh thu nhỏ mục lục bằng ảnh thật.
Khi thêm một trò chơi mới, đặt bản gốc vào `build/<게임>/` rồi cập nhật đồng thời danh sách `GAMES` trong `build/build.js` và thẻ tương ứng trong `build/series/index.src.html`.

## ① Судоку — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Что такое судоку | Тренировочная доска 4×4, 9×9 лёгкая и обычная |
| 2 | Подсчёт штрафов | Лупа штрафов |
| 3 | Лепка чаши | Все ответы для досок с 2–6 пустыми ячейками — как высоты чаши |
| 4 | Почему «энергия» | Пусти шарик |
| 5 | Лепка чаши (обучение) | Учим таблицу штрафов |
| 6 | Катание шарика (вывод) | Настройка встряски, блок «ИИ решает» |
| Гонка | Ха-ру 0 · Сия 0.45 · Моа 0.9 | Прогноз, гонка, 10 раундов |

Основная статья: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

Проверка (фиксированный seed, 40 раундов): Ха-ру 40 из 40 застряли в маленькой яме · Сия 40/40 успех (в среднем 959 шагов) · Моа 0/40

## ② Монетная игра из «Пиратов Великой эпохи 4» — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Две монетные игры (оставить 1 монету · передвинуть монеты) | — |
| 2 | Джуфбот и монетная игра «оставь одну» | Выбор количества монет и первого хода, совет Ха-ру |
| 3 | Рассуждение с конца (дерево игры) | Таблица побед/поражений для 1–25 монет, блок «ИИ решает» (первый ход всегда выгоден?) |
| 4 | Обучение через самоигру (Q-обучение) | Таблица очков за 1–1000 партий, Джуфбот и 100 партий |
| 5 | Передвинуть монеты — перебор всех ходов (поиск в ширину) | Ручной ход, расстановка по ходам, проверка по статье |
| Поединок | ИИ, обученный Ха-ру (10 партий), Сией (100) и Моа (1000), против Джуфбота | Прогноз, поединок |

Проверка: проигрышные позиции 1, 5, 9, 13, 17, 21, 25 · средняя победа против Джуфбота (10 семян) 10 партий 16 / 100 партий 90 / 300 и более 100 · расстановка «передвинуть монеты», 10 вариантов, минимум 2 хода · в пятиходовом решении из поиска второй ход — пустой, и на четвёртом уже «ёёё».

Оригинальные игровые картинки и изображения персонажей не использовались (только описание правил). Промпт для пиксель-арта: `COVER_PROMPTS_ai_game_coin.md`

## ③ Кости из «Пиратов Великой эпохи 2» — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Покер с пятью костями (три игрока, одна переброска), таблица комбинаций | — |
| 2 | Три игрока за столом | Игра с Джуфботом и Ко-Ко, совет Ха-ру (точная вероятность) |
| 3 | Подсчёт всех случаев | Перебор 7 776 исходов, блок ИИ-решения (старшинство комбинаций?) |
| 4 | Выбор, какие кости перебросить (полный перебор) | Вероятность победы при каждом варианте оставить кости |
| 5 | Прикидка броском (Монте-Карло) | Бросаем по 10, 100, 1 000 раз и сравниваем с правильным ответом |
| Поединок | Чутьё · 30 раз · 300 раз · подсчёт всех случаев | 200 одинаковых партий, ожидаемый процент побед |

Проверка (фиксированное зерно, 1 500 партий, ожидаемый шанс): интуиция 33.4% · 30 раз 33.2% · 300 раз 35.4% · перебор всех 35.7%. Число исходов первого броска по комбинациям: 6·150·300·240·1 200·1 800·3 600·480 (стрит < фулл-хаус, старшая карта < одна пара).

## ④ Блэкджек из «Пиратов Великой эпохи 2» — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Блэкджек только с «взять» и «стоп» (дилер берёт до 17, колода бесконечная) | — |
| 2 | Партия с дилером Джуфботом | Совет Ха-ру (два ожидаемых значения) |
| 3 | Анализ дилера | Распределение итогов по карте дилера |
| 4 | Таблица ожидаемых значений (Беллман) | Таблица «взять/стоп», блок «ИИ решает» (при 16 всегда стоп?) |
| 5 | Обучение на опыте (Монте-Карло, начало исследования) | Обучение на 1 тыс., 10 тыс. и 100 тыс. раздачах, сравнение с эталонной таблицей |
| Поединок | Имитация дилера · никогда не перебор · выученная таблица | 20 000 одинаковых раздач, график накопленных фишек |

Проверка: при карте дилера 6 перебор 42.3% · средний лучший итог −2.42% за раздачу, имитация дилера −5.67%, без перебора −9.07% · таблица после 100 тыс. раздач совпадает с эталоном в 192/200 (среднее по 5 семенам).

## ⑤ Гонка слаймов — состав
| Шаг | Содержание | Решить самому |
|---|---|---|
| 1 | Лаборатория слаймов (5 слаймов, состояния, фиксированные выплаты), задача с многоруким бандитом | — |
| 2 | Ставить самому | Экран гонки, журнал Ха-ру |
| 3 | Исследование и использование (ε-жадность) | ε 0 · 0.1 · 0.3, раскрытие настоящих долей, блок «ИИ решает» (только популярный слайм?) |
| 4 | Бонус за неизвестное (UCB) | Три способа × 20 раз × 1 000 гонок |
| 5 | Выбор по состоянию (контекстный бандит) | Среднее по 15 вариантам (слайм × состояние) |
| Поединок | Только «Мянгиги» · ε-жадность · по состоянию | Одни и те же 1 000 гонок, график печенек |

Проверка (200 000 гонок): возвращаемая доля Мялыш 0.83 · Комочек 1.06 (единственный больше 1) · найден Комочек за 1 000 гонок: UCB 14/20, ε-жадный 9/20, без исследования 4/20 · доход в печеньках: выбор по состоянию +202, только Мялыш −157.

Оригинальные игровые картинки и персонажи (③④ KOEI «Пираты Великой эпохи 2», ⑤ NCsoft «Lineage» — слаймы и NPC) не использовались (только правила и структура, деньги заменены тренировочными фишками и кукисами). Картинки — пиксель-арт, созданный в Genspark (обложки, фон, спрайты, сцены результатов; конверсия в WebP — `build/import_art.py`). Промпты: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## Исправления
- v1.7 (2026-11-27): пиксель-арт для ③ ④ ⑤ — обложки и миниатюры оглавления, стол и кости в «Костях», карточные столы, рубашки карт и мимика дилера-Джуфбота в блэкджеке, трасса слаймов (дорожки и финиш по картинке), пять слаймов (включая прыжковые кадры), сцены результатов трёх игр (обложки результатов в build/game.js). Исправлена раскладка столов на мобильном. Картинка кассы отложена из-за сетки.
- v1.6 (2026-11-27): добавлены ③ Кости «Пиратов Великой эпохи 2», ④ Блэкджек «Пиратов Великой эпохи 2», ⑤ Гонка слаймов (обучение с подкреплением); в оглавлении три карточки (лабиринт — ⑥ в разработке), звуки (кости, карты, слаймы, старт), общие build/game.js·game.css·kgcommon.py, проверки code/check_dice·blackjack·slime.js, три промпта для Genspark. Временная обложка заменится автоматически, когда появятся картинки.
- v1.5 (2026-11-22): облегчённая версия (ai-lab-extend) — шесть блоков формул ассистента в ① и ② переписаны в порядке «словами → картинкой → на числах → формулой (свёрнуто)». Формулы, видимые сразу на экране: ① 36→3, ② 23→2 (без обозначений размера доски, code/formula_count.py). Расчёты в 30-секундном повторении и на этапах чаши переписаны словами. Число тестов и узлов Указателя знаний не изменилось.
- v1.4 (2026-11-21): добавлены звуки (build/sfx.js, без звуковых файлов, через Web Audio) — ② звон монет, ИИ думает/растерян, скольжение монет, успех, фанфары победы, трагичный конец; ① звук установки числа, сигнал нарушения, фанфары при заполнении, результат гонки. Кнопка включения/выключения звука (запоминается в браузере).
- v1.3 (2026-11-21): ② Пиксельная графика игры с монетами — обложка, экран игры «Оставить 1 монету» (портовая таверна, АбаБот, окно диалога, выбор игроков Хару/Сия/Моа, сцена результата), экран стола «Перенос монет» (золотые и серебряные монеты скользят при перемещении), миниатюры карточек оглавления.
- v1.2 (2026-11-21): ① Пиксельная обложка судоку и две сцены (создание миски, гонки) обновлены, миниатюра карточки оглавления заменена.
- v1.1 (2026-11-21): ② Добавлена игра с монетами «Эпоха великих открытий 4», в оглавлении ③ Лабиринт (в разработке) перенесён, ① в конце раздела добавлена ссылка на ②. Стиль общих блоков пояснений вынесен в build/page.css.
- v1.0 (2026-11-21): Оглавление серии и первая публикация ① Судоку.

---

<a id="vi"></a>

# Loạt game với AI

Đây là loạt giải thích trong phòng thí nghiệm, nơi Haru, Sia và Moa, các thành viên trong phòng, trực tiếp chơi và theo dõi cách AI giải cùng game.

- Mục lục loạt: https://adminmrobo.github.io/ai_game_lab/index.vi.html
- Bài viết: Ahn Sangsun (Giám đốc (Công ty) M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

| Phần | Trò chơi | Chủ đề | Trang |
|---|---|---|---|
| ① | Sudoku | AI giải sudoku như thế nào? — Mô hình năng lượng (nặn bát · lăn bóng) | [sudoku/](https://adminmrobo.github.io/ai_game_lab/sudoku/) |
| ② | Game đồng xu Đại hàng hải 4 | AI tìm nước thắng như thế nào? — Tính ngược từ cuối (cây trò chơi) · Tự chơi để học (học Q) · Tìm mọi nước (tìm theo chiều rộng) | [coin/](https://adminmrobo.github.io/ai_game_lab/coin/) |
| ③ | Xúc xắc Đại hàng hải 2 | AI chọn theo xác suất như thế nào? — Đếm mọi trường hợp (số trường hợp) · Gieo thử để ước lượng (Monte Carlo) | [dice/](https://adminmrobo.github.io/ai_game_lab/dice/) |
| ④ | Blackjack Đại hàng hải 2 | AI quyết định rút hay dừng như thế nào? — Suy từ phía nhà cái · Bảng kỳ vọng (Bellman) · Chơi rồi lấy trung bình (Monte Carlo học) | [blackjack/](https://adminmrobo.github.io/ai_game_lab/blackjack/) |
| ⑤ | Đua slime (phỏng theo trường đua slime Lineage) | Học tăng cường học xác suất chưa biết như thế nào? — Thăm dò và khai thác (ε-tham lam) · Thưởng thêm (UCB) · Xem trạng thái rồi chọn (bandit ngữ cảnh) | [slime/](https://adminmrobo.github.io/ai_game_lab/slime/) |
| ⑥ | Mê cung | Đang chuẩn bị | — |

## Ngôn ngữ

Loạt này có bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn từ hộp 🌐 Ngôn ngữ ở menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Khi vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` (ví dụ) vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- File bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/ai_game_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Thư mục
```
index.html              시리즈 목차 (빌드 결과)
sudoku/index.html       ① 스도쿠 (빌드 결과)
coin/index.html         ② 코인 게임 (빌드 결과)
dice/ · blackjack/ · slime/   ③·④·⑤ (빌드 결과, 그림은 각 img/)
build/                  공통: common.css · page.css(해설 상자) · common.js · sprites.js(캐릭터 96px) · kgx.js(지식 색인) · backbone.json · build.js
build/series/           시리즈 목차 원본
build/sudoku/           ① 원본: src.html · sudoku.js(엔진) · puzzles.json · kg_defs.py
build/coin/             ② 원본: src.html · coin.js(엔진) · kg_defs.py
build/dice/ · build/blackjack/ · build/slime/   ③·④·⑤ 원본: src.html · 엔진(dice.js · bj.js · slime.js) · kg_defs.py · nums.json(검산이 적는 숫자) · cover.html(임시 표지)
build/game.js · game.css · kgcommon.py · make_temp_covers.py   ③~⑤ 공통(게임 화면 도우미, 임시 표지, 지식 색인 도우미)
code/check_*.js         편별 검산
COVER_PROMPTS_*.md      픽셀아트 표지·장면 지시문
```

## Build và kiểm tra
```
python3 build/sudoku/kg_defs.py   # ① 지식 색인·참고문헌·서지
python3 build/coin/kg_defs.py     # ②
python3 build/dice/kg_defs.py; python3 build/blackjack/kg_defs.py; python3 build/slime/kg_defs.py   # ③~⑤
node code/check_dice.js; node code/check_blackjack.js; node code/check_slime.js   # ③~⑤ 검산 + nums.json 기록(빌드 전에)
node build/build.js               # 목차와 모든 게임 페이지
node code/check_sudoku.js         # ① 정답 유일성, 짝 수, 그릇 모양, 벌점표 학습, 레이스 40판
node code/check_coin.js           # ② 지는 자리 1+4N, Q 학습 판 수별 결과, 동전 옮기기 최단 2수, 공략글 검산
```
Các số `@@tên@@` trong phần ③~⑤ được điền từ `nums.json` do script kiểm tra ghi lại. Khi đặt ảnh bìa `<게임>/img/<게임>_cover.webp` (+`_960`), bản dựng sẽ thay ảnh bìa tạm và ảnh thu nhỏ mục lục bằng ảnh thật.
Khi thêm một trò chơi mới, đặt bản gốc vào `build/<게임>/` rồi cập nhật đồng thời danh sách `GAMES` trong `build/build.js` và thẻ tương ứng trong `build/series/index.src.html`.

## ① Sudoku — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Sudoku là game thế nào | Bảng luyện 4×4, 9×9 dễ · vừa |
| 2 | Đếm phạt | Kính lúp phạt |
| 3 | Dựng hình bát | Vẽ chồng độ cao phạt của mọi đáp án các bảng có 2 đến 6 ô trống |
| 4 | Vì sao gọi là "năng lượng" | Thả bóng thử |
| 5 | Nặn bát (học) | Học bảng phạt |
| 6 | Lăn bóng (suy luận) | Điều chỉnh lắc, mục AI phán đoán |
| Cuộc đua | Haru 0 · Sia 0,45 · Moa 0,9 | Dự đoán, đua, quay 10 ván |

Bài báo gốc: Hoover, Blayney, Whittington (2026). *Classical Energies Learn to Reason 1,000x Faster than Looped Models*. arXiv:2611.17309

Kiểm tra (hạt giống cố định 40 ván): Haru 40/40 ván đều kẹt trong hố nhỏ · Sia 40/40 thành công (trung bình 959 bước) · Moa 0/40

## ② Game đồng xu Đại hàng hải 4 — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Hai game đồng xu (giữ 1 đồng xu · chuyển đồng xu) | — |
| 2 | AbaBot và trò để lại 1 đồng | Chọn số lượng ban đầu và người đi trước, lời gợi ý của Haru |
| 3 | Tính ngược từ cuối (cây trò chơi) | Bảng thắng thua 1~25 đồng, mục AI phán đoán (người đi trước luôn có lợi?) |
| 4 | Tự chơi để học (Q-learning) | Bảng điểm 1~1000 ván, AbaBot và 100 ván |
| 5 | Chuyển đồng xu — tìm mọi nước (tìm theo chiều rộng) | Tự chuyển, bố trí theo nước, kiểm tra bài hướng dẫn |
| Đối đầu | AI được luyện 10 ván của Haru · 100 ván của Sia · 1000 ván của Moa đấu với AbaBot | Dự đoán, đối đầu |

Kiểm tính: ô thua 1, 5, 9, 13, 17, 21, 25 · thắng trung bình trước AbaBot (10 hạt giống) 10 ván 16 / 100 ván 90 / từ 300 ván trở lên 100 · 10 cách xếp trò dời đồng xu, ngắn nhất 2 nước · lời giải năm nước trong phần tóm tắt tìm kiếm: nước thứ 2 là nước thừa, đến nước thứ 4 đã ra bạc bạc vàng vàng vàng.

Không dùng tranh và nhân vật của game gốc (chỉ mô tả luật). Hướng dẫn pixel art: `COVER_PROMPTS_ai_game_coin.md`

## ③ Xúc xắc Đại hàng hải 2 — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Poker năm xúc xắc của ba người (được gieo lại một lần), bảng bộ | — |
| 2 | Ba người ngồi quanh bàn quán rượu | Đấu với AbaBot và ếch ruồi, lời gợi ý của Haru (xác suất thắng chính xác) |
| 3 | Đếm mọi trường hợp | Đếm 7.776 trường hợp, mục AI phán đoán (bộ bài có thứ tự quý như thế nào?) |
| 4 | Chọn xúc xắc để gieo lại (liệt kê đầy đủ) | Xác suất thắng khi giữ theo từng tình huống |
| 5 | Gieo thử để ước lượng (Monte Carlo) | Gieo 10, 100, 1.000 lần rồi so với đường đáp đúng |
| Đối đầu | Cảm · 30 lần · 300 lần · đếm mọi trường hợp | 200 ván giống nhau, tỉ lệ thắng kỳ vọng |

Kiểm tra (hạt giống cố định 1.500 ván, tỷ lệ thắng kỳ vọng): đoán 33,4% · 30 lần 33,2% · 300 lần 35,4% · đếm mọi trường hợp 35,7%. Số trường hợp của hạng bài tung đầu: 6·150·300·240·1.200·1.800·3.600·480 (sảnh < cù lũ, không đôi < một đôi).

## ④ Blackjack Đại hàng hải 2 — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Blackjack chỉ có rút và dừng (nhà cái dừng ở 17, bộ bài vô hạn) | — |
| 2 | Một ván với AbaBot làm nhà cái | Lời gợi ý của Haru (hai kỳ vọng) |
| 3 | Suy từ nhà cái | Phân bố kết quả cuối theo lá bài nhà cái |
| 4 | Bảng kỳ vọng (Bellman) | Bảng rút/dừng, mục AI phán đoán (16 thì luôn dừng?) |
| 5 | Chơi rồi lấy trung bình (Monte Carlo học, bắt đầu thăm dò) | Học 1 nghìn, 10 nghìn, 100 nghìn ván, so với bảng đáp đúng |
| Đối đầu | Bắt chước nhà cái · không bao giờ quá · bảng đã học | Cùng 20 nghìn ván bài, biểu đồ chip tích lũy |

Kiểm tra: khi nhà cái là 6 thì xác suất quá là 42,3% · trung bình mỗi ván bảng tốt nhất −2,42%, bắt chước nhà cái −5,67%, không quá −9,07% · học 100 nghìn ván, trùng đáp đúng 192/200 (trung bình 5 hạt giống).

## ⑤ Đua slime — Cấu trúc
| Bước | Nội dung | Tự chơi thử |
|---|---|---|
| 1 | Đường đua slime của phòng (5 con, trạng thái, tỉ lệ cố định), bài toán máy đánh bạc nhiều khe | — |
| 2 | Cổ vũ trực tiếp | Màn đua, bảng ghi chép của Haru |
| 3 | Thăm dò và khai thác (ε-tham lam) | ε 0 · 0,1 · 0,3, mở phần thưởng thật, mục AI phán đoán (chỉ con đang nổi?) |
| 4 | Thưởng thêm (UCB) | Ba cách × 20 lần × 1.000 cuộc đua |
| 5 | Xem trạng thái rồi chọn (bandit ngữ cảnh) | Trung bình 15 trường hợp (slime × trạng thái) |
| Đối đầu | Chỉ Mallang · ε-tham lam · xem trạng thái | Cùng 1.000 cuộc đua, biểu đồ thu chi bánh quy |

Kiểm chứng (200 nghìn lượt đua): phần thưởng trung bình Malang 0,83 · Mongri 1,06 (duy nhất vượt 1) · với 1.000 lượt tìm được Mongri UCB 14/20, ε-tham lam 9/20, không khám phá 4/20 · cân bằng cookie xem trạng thái +202, chỉ Malang −157.

Không dùng tranh và nhân vật của game gốc (③④ KOEI 「Đại hàng hải 2」, ⑤ NC Soft 「Lineage」 slime và NPC): chỉ mô tả luật và khung (thay tiền bằng chip thực hành, bánh quy). Tranh là pixel art làm bằng Genspark (bìa, nền, sprite, cảnh kết quả, chuyển WebP bằng `build/import_art.py`), hướng dẫn tranh: `COVER_PROMPTS_ai_game_dice.md` · `_blackjack.md` · `_slime.md`

## Nội dung đã sửa
- v1.7 (2026-11-27): phản ánh pixel art ③·④·⑤ — thumbnail bìa và mục lục, bàn xúc xắc và hình xúc xắc, bàn bài blackjack, biểu cảm trợ lý AbaBot và mặt sau lá bài, đường đua slime (bố trí làn và vạch đích theo tranh), năm con slime (kèm hình nhảy), cảnh kết quả ba game (lớp phủ kết quả trong build/game.js). Chỉnh bố trí bàn trên màn hình điện thoại. Tranh quầy vé được giữ lại do vấn đề họa tiết lưới.
- v1.6 (2026-11-27): thêm ③ Xúc xắc Đại hàng hải 2 · ④ Blackjack Đại hàng hải 2 · ⑤ Đua slime (học tăng cường), mục lục 3 thẻ (mê cung là ⑥ đang chuẩn bị), hiệu ứng âm thanh (xúc xắc, lá bài, slime, xuất phát), build/game.js · game.css · kgcommon.py dùng chung, kiểm tra code/check_dice · blackjack · slime.js, 3 hướng dẫn tranh Genspark. Bìa tạm tự chuyển khi có tranh.
- v1.5 (2026-11-22): bản giải thích dễ (ai-lab-extend) — viết lại 6 hộp công thức của trợ lý trong ① và ② theo thứ tự 'nói bằng lời → xem bằng hình → thử bằng số → viết công thức (gấp)'. Số công thức hiện trực tiếp: ① 36→3 chỗ, ② 23→2 chỗ (không tính ghi kích thước bảng, code/formula_count.py). Đổi công thức tính trong bước 30 giây ôn tập và nặn bát thành lời. Số câu đố và số nút chỉ mục kiến thức không đổi.
- v1.4 (2026-11-21): thêm hiệu ứng âm thanh (build/sfx.js, tạo bằng Web Audio không cần file âm thanh) — ② tiếng đồng xu leng keng, tiếng suy nghĩ/hoảng của AbaBot, tiếng đồng xu trượt, tiếng thành công, kèn chiến thắng, tiếng thua thảm; ① tiếng đặt số, còi báo vi phạm luật, kèn hoàn thành, kết quả đua. Thêm nút bật/tắt âm thanh (được trình duyệt ghi nhớ).
- v1.3 (2026-11-21): ② Đã thêm pixel art trò chơi đồng xu — bìa, màn hình trò chơi Giữ lại 1 đồng xu (quán rượu bến cảng, AbaBot, khung hội thoại, chọn nhân vật Haru/Sia/Moa, cảnh kết quả), màn hình bàn Di chuyển đồng xu (đồng vàng và bạc trượt sang vị trí mới), ảnh thu nhỏ thẻ mục lục.
- v1.2 (2026-11-21): ① Đã cập nhật bìa pixel art Sudoku và hai cảnh (tạo bát, đua), thay ảnh thu nhỏ thẻ mục lục.
- v1.1 (2026-11-21): ② Đã thêm trò chơi đồng xu Đại hàng hải 4; mục lục ③ chuyển sang Mê cung (đang chuẩn bị); liên kết ② ở cuối phần ①. Đã tách kiểu khung giải thích chung sang build/page.css.
- v1.0 (2026-11-21): Mục lục loạt bài và công bố đầu tiên ① Sudoku.
