# 화면 설계서

피클이 이 문서를 보고 미니앱을 새로 작성할 때 쓰는 기준이에요. 화면, 문구, 숫자 규칙은 이 문서를 따라 주세요. 완성된 모습은 `index.html`과 같아야 해요.

## 데이터

- 주소: https://10bagger.net/data/theme_top10.json (GET, 로그인 없음, 약 1KB)
- 모양: `as_of`(YYYY-MM-DD), `stale`(true/false), `top` 10개(`rank`, `name`, `avg_return_pct`, `member_count`)
- 한국 장 마감 뒤 하루 한 번 바뀌어요.
- 앱은 저장값 `theme_ranking`(받은 JSON에 `fetched_at`을 더한 것)로 화면을 채워요. 받은 순위가 없을 때 누르는 "예시 화면"만 예외예요. 앱이 직접 인터넷에 접속하지 않아요.

## 화면 (위에서 아래로)

1. 안내 칸: 필요할 때만 보여요(아래 "상태").
2. 날짜 줄: "12월 30일 장 마감 기준". 올해가 아니면 앞에 "2025년 "처럼 연도를 붙여요.
3. 제목: "테마 랭킹"
4. 타일 10개: 6칸 격자, 간격 6px. 1위는 6칸, 2·3위는 3칸씩, 4~9위는 2칸씩, 10위는 6칸이고 가로로 배치해요.
   - 타일 안: "1. CDMO"처럼 순위와 이름, "+10.58%", "6종목". 이름은 최대 2줄이에요.
   - 등락률은 소수점 둘째 자리까지. 오르면 +, 내리면 -를 붙여요. 0은 "0.00%"예요.
   - 배경: 0 이상은 rgb(98,218,116), 0 미만은 rgb(240,123,114).
   - 배경 투명도: 0.18 + 0.58 x (절댓값 - 최소) / (최대 - 최소). 최대와 최소가 같으면 0.4. 최대·최소는 화면에 있는 10개의 절댓값 기준이에요.
5. 설명: "색이 진할수록 등락 폭이 커요. 종목 수를 반영해 순위를 매겨서 평균 등락률 순서와 다를 수 있어요."
6. 출처: "출처: 10Bagger. 투자 조언이 아니에요."
7. 화면 맨 아래 고정 버튼 1개: "최신 순위 받기"

순위를 받은 적이 없으면 2~6번 대신 이렇게 보여요.
- "오늘 어떤 테마가 올랐는지 볼까요?"
- "버튼을 누르면 피클이 10Bagger에서 상위 10개 테마를 읽어 와요."
- 글자만 있는 버튼 "예시 화면 보기"(`id="show-sample"`). 초록색은 "최신 순위 받기"에만 써요.

## 예시 화면

처음 받은 사람이 순위를 받기 전에 화면을 미리 볼 수 있어요. 스토어 소개 이미지도 이 화면으로 찍어요.

- "예시 화면 보기"를 누르면 2026년 12월 30일 실제 순위 10개를 같은 타일 화면으로 보여요. 지어낸 숫자는 쓰지 않아요.
- 날짜 줄은 "예시 · 12월 30일 장 마감 기준"이에요. 2027년부터는 다른 날짜와 같은 규칙으로 "예시 · 2026년 12월 30일 장 마감 기준"이 돼요.
- 예시 순위는 앱 코드에만 두고 저장하지 않아요. 앱을 다시 열면 순위를 받기 전 화면이 나와요.
- 예시를 보는 중에도 "최신 순위 받기"를 누를 수 있어요. 새 순위가 오면 예시와 "예시 · " 글자가 사라져요.
- 보여 줄 순위가 저장돼 있으면 "예시 화면 보기" 버튼은 숨겨요.

## 버튼

링크로 만들고, 주소는 아래와 같아요. 피클이 한 줄 120자까지만 받아서 그 안으로 줄였어요. `fetched_at`은 빼지 마세요.

```text
prompt:테마 랭킹 받아 줘. https://10bagger.net/data/theme_top10.json 에 fetched_at(현재 시각) 더해 theme_ranking에 저장(실패는 theme_error)
```

## 상태

| 상황 | 안내 | 버튼 |
|---|---|---|
| 버튼을 누르고 기다릴 때(최대 5분) | 피클이 순위를 읽으면 여기에 바로 보여요. 채팅으로 넘어가지 않으면 피클에게 “테마 랭킹 새로 받아 줘”라고 말해 주세요. | 다시 받기 |
| 5분이 지났거나, `theme_error`가 `fetched_at`보다 늦거나, 받은 값의 모양이 틀릴 때 | 최신 순위를 받지 못했어요. 12월 30일 순위를 보여드려요. (이전 순위가 없으면 "다시 받아 주세요.") | 다시 받기 |
| `stale`이 true일 때 | 기준일이 오래됐어요. 10Bagger 데이터가 갱신되면 다시 받을 수 있어요. | 최신 순위 받기 |

- 기다리거나 실패해도 이전 순위는 지우지 않아요.
- 기다리는 중에도 버튼은 누를 수 있어요.
- 저장값이 바뀌면 앱을 새로 열지 않아도 화면이 바뀌어요.

## 지킬 것

- 앱을 열 때는 아무것도 저장하지 않아요. 버튼을 누를 때만 `theme_asked`(누른 시각, 그때의 `theme_ranking`)와 `theme_last_good`을 저장하고, 지난 `theme_error`를 지워요. 그래야 다시 받은 뒤에 실패 안내가 남지 않아요.
- "예시 화면 보기"를 눌러도 아무것도 저장하지 않아요.
- 저장값은 글자로만 화면에 넣어요. HTML로 해석하지 않아요.
- 다시 정렬하거나 추측하지 않아요. 종목 이름, 종목 가격, 매수·매도 표현, 오른 이유, 외부 링크를 넣지 않아요.

## 스토어

- 이름: 오늘의 테마 랭킹 / 카테고리: Finance / 메이커: 10Bagger
- 한 줄 소개: 오늘 많이 오른 한국 주식 테마 10개를 한눈에 봐요
- 소개 이미지 설명: 테마별 평균 등락률 순위예요. 투자 조언이 아니에요.
- "받은 뒤 맡길 수 있는 일" 설명: 한국 증시 마감 기준으로 많이 오른 테마 10개를 10Bagger에서 받아 와요.
- 소개 이미지: `promo_screens`의 `show`를 `{"tap": ["#show-sample"], "scroll": 0}`으로 둬요.
- `example_content`는 `{}`로 비워요. 값을 넣으면 처음 받은 사람의 앱에도 들어가요.

## 스타일

```css
:root {
  color-scheme: light;
  --page: #f9faf8; --line: rgba(27,29,25,.08);
  --main: #1b1e1b; --sub: #424b43; --dim: #626e64;
  --brand: #62da74; --on-brand: #0b1a0e; --focus: #1d7e2c;
  --warn: #a45110; --warn-bg: rgba(242,146,74,.12);
}
* { box-sizing: border-box; margin: 0; }
html, body { height: 100%; }
body {
  display: flex; flex-direction: column; background: var(--page); color: var(--main);
  font-family: "Noto Sans KR", "Apple SD Gothic Neo", system-ui, sans-serif;
  word-break: keep-all; -webkit-font-smoothing: antialiased;
}
[hidden] { display: none !important; }
main { flex: 1; min-height: 0; overflow-y: auto; width: 100%; max-width: 560px; margin: 0 auto; padding: 20px 16px 12px; }
.date { font-size: 13px; color: var(--dim); }
h1 { font-size: 22px; line-height: 1.35; font-weight: 700; letter-spacing: -.02em; }
header { padding: 0 4px 12px; }
.note { margin-bottom: 12px; padding: 12px 14px; border-radius: 12px; font-size: 14px; line-height: 1.5; background: rgba(27,29,25,.05); color: var(--sub); }
.note.warn { background: var(--warn-bg); color: var(--warn); }
.tiles { list-style: none; padding: 0; display: grid; grid-template-columns: repeat(6, 1fr); gap: 6px; }
.tile {
  grid-column: span 2; min-width: 0; min-height: 92px; padding: 10px; border-radius: 12px;
  display: flex; flex-direction: column; justify-content: space-between; gap: 4px;
  background: rgba(98,218,116,var(--a));
}
.tile.down { background: rgba(240,123,114,var(--a)); }
.tile:nth-child(1) { grid-column: span 6; min-height: 112px; padding: 14px; }
.tile:nth-child(2), .tile:nth-child(3) { grid-column: span 3; }
.tile:nth-child(10) { grid-column: span 6; min-height: 56px; flex-direction: row; align-items: center; }
.name { min-width: 0; font-size: 14px; line-height: 1.3; font-weight: 600; overflow-wrap: anywhere; display: -webkit-box; -webkit-box-orient: vertical; -webkit-line-clamp: 2; overflow: hidden; }
.tile:nth-child(1) .name { font-size: 24px; font-weight: 700; }
.value { display: flex; flex-wrap: wrap; align-items: baseline; column-gap: 6px; font-variant-numeric: tabular-nums; }
.tile:nth-child(10) .value { flex: none; }
.pct { font-size: 15px; font-weight: 700; }
.tile:nth-child(1) .pct { font-size: 22px; }
.count { font-size: 12px; color: var(--sub); }
.tile:nth-child(1) .count { font-size: 14px; }
footer { padding: 12px 4px 0; font-size: 12px; line-height: 1.6; color: var(--dim); }
#empty { min-height: 100%; display: flex; flex-direction: column; justify-content: center; padding: 0 12px 40px; }
#empty h2 { font-size: 26px; line-height: 1.35; letter-spacing: -.02em; }
#empty p { margin-top: 12px; font-size: 15px; line-height: 1.6; color: var(--sub); }
.link {
  align-self: flex-start; min-height: 44px; margin-top: 12px; padding: 0; border: 0; background: none;
  color: var(--sub); font: inherit; font-size: 15px; text-decoration: underline; text-underline-offset: 3px; cursor: pointer;
}
.bar { flex: none; border-top: 1px solid var(--line); padding: 10px 16px calc(16px + env(safe-area-inset-bottom)); }
.btn {
  display: flex; align-items: center; justify-content: center; width: 100%; max-width: 528px; height: 48px; margin: 0 auto;
  border-radius: 999px; background: var(--brand); color: var(--on-brand); font-size: 16px; font-weight: 700; text-decoration: none;
}
.btn:focus-visible, .link:focus-visible { outline: 2px solid var(--focus); outline-offset: 2px; }
```
