# 매일 아침 주봉 차트 + 뉴스 브리핑 봇

매일 아침 **한국시간 6:30**에 두 개의 메시지를 텔레그램으로 보내줍니다.

1. 금·비트코인·나스닥·S&P500·코스피·코스닥·미국채 10년물·원달러 환율·달러지수 **주봉 차트** (`generate_charts.py`)
2. **부동산 주요 뉴스 + 부동산 외 오늘의 핵심 뉴스** 요약 (`news_digest.py`)
3. 그 요약을 읽어주는 **음성 메시지** (같은 스크립트)

뉴스는 구글 뉴스 RSS와 한국경제 부동산 RSS에서 제목·링크를 모아 **실마리**로 쓰고,
Gemini 검색 그라운딩으로 모델이 원문 기사를 직접 찾아 읽은 뒤 브리핑을 씁니다.
GitHub Actions로 실행됩니다.

> RSS의 description에는 제목만 들어 있어(구글 뉴스는 제목+매체명 반복, 한경은 빈 값)
> 그것만 요약하면 '제목 다시 쓰기'를 벗어날 수 없습니다. 그래서
> **1단계 검색 조사 → 2단계 JSON 정리** 두 번으로 나눠 호출합니다
> (구조화 출력과 검색 도구를 동시에 쓸 수 없기 때문). 1단계가 실패하면
> 제목만 보고 요약하는 예전 방식으로 자동으로 물러납니다.
> 검색 조사를 끄려면 워크플로에 `ENABLE_GROUNDING: "0"` 을 넣으면 됩니다.

## 역발상 스윙 신호 (매일 오후 2시 반쯤)

`swing_signals.py` 가 코스피·코스닥·SCHD·QQQM·비트코인·이더리움을 살펴
**매수·매도 각각 대기 / 추천 / 강력추천** 으로 나눠 텔레그램으로 보냅니다.
신호만 알려 주며, 주문은 절대 넣지 않습니다.

보내는 것 세 가지
1. 등급 요약 메시지 (어제와 달라진 것 포함)
2. 한 장 요약 그림: 오늘 등급표 + 최근 40일 등급 변화
3. 자세히 보기 HTML 파일: 대상별 주봉 차트, 주봉 RSI, 심리 지수, 점수 근거

점수 매기는 법 (기준 숫자는 모두 `swing_config.toml`)
- 주봉 RSI: 매수는 35 이하 1점, 30 이하 2점 / 매도는 75 이상 1점, 80 이상 2점
- 투자 심리 (남들이 겁낼수록 매수 점수, 들뜰수록 매도 점수)
  - 공포·탐욕 지수: SCHD·QQQM은 CNN 지수(못 받으면 VIX 환산), 비트코인·이더리움은 alternative.me 코인 지수
  - VIX 기간구조(SCHD·QQQM): 단기 VIX ÷ 3개월 VIX. 1 이상이면 단기 공포 급등(매수 점수), 0.85 이하면 지나친 안심(매도 점수)
  - 글·댓글 분위기: 네이버 증권 종목토론(코스피·코스닥은 대표 ETF 토론방) 최근 글과,
    슈카월드·전인구경제연구소 등 유튜브 채널의 최근 영상 중 **대상과 관련된 영상의 댓글**(코스피·코스닥·비트코인·이더리움만)을
    비관·낙관으로 나눠 비율을 냄 (`GEMINI_API_KEY` 가 있으면 Gemini가 분류, 없으면 단어 목록)
  - 둘 다 있으면 둘 중 큰 점수만 반영
- 가격 위치: 52주 고점 대비 20% 이상 하락이면 매수 1점, 40주 평균선보다 20% 이상 위면 매도 1점
- 3점 이상 추천, 4점 이상 강력추천. 단, 추천 이상은 주봉 RSI와 심리가 둘 다 맞아야 하고, 강력추천은 반등(매도는 꺾임) 확인까지 있어야 함

레버리지(KORU, KODEX 코스닥150레버리지, TQQQ, BITX, ETHU)는 따라가는 대상이
**강력추천일 때만** 메시지와 그림에 나옵니다.

등급 기록은 저장소에 올리지 않고 GitHub Actions 캐시(`state/history.csv`)에 둡니다.
첫 실행 때는 지난 40일을 다시 계산해 채우며, 이때 국내 토론방 분위기는 과거 값을 구할 수 없어 빠집니다.
캐시는 7일 넘게 안 쓰면 지워지니, 오래 멈췄다 다시 켜면 기록이 처음부터 다시 쌓입니다.

공개 저장소는 60일 동안 변경이 없으면 GitHub가 예약 실행을 끕니다. 그래서 예약 실행 때
마지막 변경이 40일을 넘었으면 봇이 `.github/keepalive.txt` 에 날짜를 적어 올려 일정이 계속 돌게 합니다.

월간 성적표: **Swing Monthly Review** 워크플로가 매달 22일 저녁 7시 반쯤 지난 1년 성적표, 지난 한 달
실제 알림 기록, 기준 조정 제안을 텔레그램으로 보냅니다. 기준은 바꾸지 않습니다. Run workflow 로 바로 받을 수도 있습니다.

기준 점검(한 달에 한 번 권장): Actions 탭 → **Swing Signals → Run workflow** 에서 `review` 를 켜면
지난 1년을 지금 기준으로 다시 계산해, 대상별로 등급이 며칠 나왔는지와 신호 4주·8주 뒤 평균 수익률·맞은 비율을
실행 로그(Compute signals 단계)에 출력합니다. 텔레그램으로는 보내지 않습니다.
명령으로는 `gh workflow run swing-signals.yml -f review=true` (API: workflow_dispatch, inputs.review=true).

시험 실행: Actions 탭 → **Swing Signals → Run workflow** 에서
`dry_run` 을 켜면 텔레그램으로 보내지 않고 결과 파일만 Artifacts 로 남깁니다.

## 설정 방법 (한 번만)

### 1. 텔레그램 봇 & Chat ID 준비
- 텔레그램에서 `@BotFather` → `/newbot` → **봇 토큰** 받기
- 만든 봇에게 아무 메시지나 전송 → `@userinfobot`에게 말 걸어 **Chat ID** 확인

### 2. 이 폴더를 GitHub 저장소로 올리기
```bash
git init
git add .
git commit -m "daily chart bot"
git branch -M main
git remote add origin https://github.com/내계정/chart-bot.git
git push -u origin main
```

### 3. 저장소에 시크릿 등록
저장소 → **Settings → Secrets and variables → Actions → New repository secret**
- `TELEGRAM_BOT_TOKEN` : 봇 토큰
- `TELEGRAM_CHAT_ID` : Chat ID
- `YOUTUBE_API_KEY` (선택) : 스윙 신호에서 유튜브 댓글을 읽을 때 쓰는 YouTube Data API v3 키.
  Google Cloud 콘솔 → 새 프로젝트 → API 및 서비스 → 라이브러리에서 YouTube Data API v3 사용 →
  사용자 인증 정보 → API 키 만들기 (키 제한에서 YouTube Data API v3만 허용 권장). 무료 하루 10,000 단위 중 약 20~30 사용.
- `GEMINI_API_KEY` : 뉴스 요약용 Google Gemini API 키
  ([aistudio.google.com/apikey](https://aistudio.google.com/apikey) 에서 무료 발급,
  카드 등록 불필요)

> 하루 한 번 실행이라 Gemini 무료 티어 한도 안에서 충분히 돌아갑니다.
> 다른 모델을 쓰고 싶으면 워크플로에 `GEMINI_MODEL` 환경변수를 추가하면 됩니다
> (기본값 `gemini-2.5-flash`).

### 4. 테스트
저장소 → **Actions 탭 → Daily Weekly Charts → Run workflow** 로 즉시 실행해서
텔레그램에 차트가 오는지 확인.

## 자산 / 시각 바꾸기
- 자산: `watchlist.txt` 수정
- 시각: `.github/workflows/daily-charts.yml`의 cron 수정 (UTC 기준, KST-9시간)

## 뉴스 바꾸기
`news_digest.py` 상단에서 조정합니다.
- `REALTY_FEEDS` / `GENERAL_FEEDS` : 수집할 RSS 주소. 구글 뉴스는
  `GOOGLE_NEWS.format(q=quote("검색어"))` 형태로 키워드를 자유롭게 추가할 수 있습니다.
- `MAX_AGE_HOURS` : 몇 시간 이내 기사만 볼지 (기본 30시간)
- `PROMPT` : 몇 건을 고를지, 어떤 기사를 제외할지 등 요약 기준

## 음성 메시지
`edge-tts`(마이크로소프트 음성, 무료·키 불필요)로 요약을 읽어 텔레그램 음성 메시지로 보냅니다.
- 목소리 변경: 워크플로에 `TTS_VOICE` 환경변수 추가
  (`ko-KR-SunHiNeural` 기본 / `ko-KR-InJoonNeural` 남성 / `ko-KR-HyunsuMultilingualNeural`)
- 끄기: `ENABLE_TTS: "0"`
- 음성 생성이 실패해도 텍스트 메시지는 이미 전송된 뒤라 영향받지 않습니다.

## 참고
- 스케줄 실행은 GitHub 서버 부하에 따라 몇 분~수십 분 지연될 수 있습니다.
- 공개(public) 저장소는 Actions 무료. 비공개도 월 무료 할당량 내에서 충분합니다.
