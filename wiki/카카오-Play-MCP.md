---
title: 카카오 Play MCP (도구 목록)
category: 도구/스킬
tags: [mcp, 카카오, kakao, 도구, 검색, 일정, 자동화]
sources: [raw/kakao-play-mcp.md, raw/ai-digest/naver-2026-09-17.md, raw/ai-digest/naver-2026-11-13.md, raw/ai-digest/naver-2026-11-29.md]
created: 2026-06-09
updated: 2026-12-08
---

> [!tip] 핵심 takeaway
> 카카오 공식 MCP 서버([[내-MCP-커넥터-환경]]에 연결됨)가 제공하는 8개 서비스의 도구 사전.
> 네([[내-프로필]]) 입장에서 당장 쓸모: **KakaotalkChat(나에게 메모)·KakaotalkCal(일정/할일)**로 자동화 결과를 카카오로 푸시 — [[schedule-reporter-kakao]]가 손으로 구현한 그 흐름을 MCP로 즉시. **NaverSearch(뉴스·데이터랩)·YouTubeData(자막)**는 [[Claude-Code-업데이트-동향]]식 AI 업계 동향 추적을 자동화하는 입력원.
> 의외의 포인트: 같은 카카오 생태계를 개인 자동화(알림·일정·검색)에 묶어 쓰면, 본업의 알림/발송 업무 감각과도 통한다.
> 🆕 🔥 **(2026-09-17 추가) 방향이 하나 더 생겼다** — 카카오가 '모두의 AI'(10월 베타)와 'Kakao Tools'로 **서드파티 에이전트의 배포 채널**이 됐다(아래 §2026-09-17 절). 즉 카카오는 이제 *내 결과를 받는 곳*만이 아니라 **내 도구가 올라갈 수 있는 곳**이다.

## 서버
- 카카오 공식 MCP. 서버 ID `8b9464aa-7091-4f2f-b3ad-f7055a1e8c3a`. 정리일 2026-06-09.

## 서비스별 도구

**1. KakaoMap** — `SearchPlaceByKeywordOpen`(장소검색), `GetWalkDirections`/`GetBikeDirections`/`GetPublicTransitDirections`(도보·자전거·대중교통 길찾기).

**2. KakaotalkCal** — `GetCurrentTime`, `GetEvent`/`CreateEvent`(이벤트), `GetTask`/`CreateTask`(할일), `GetFriendsBirthdays`.

**3. KakaotalkChat** — `MemoChat`(나와의 채팅으로 메모 전송).

**4. TodoMate** — `loadTodoItems`/`loadTodoItemsByDateRange`(할일 조회), `loadGoals`(목표), `addTodoItem`/`updateTodoItem`(추가·완료), `updateTodoItemRemindAt`(알림 시간).

**5. NaverSearch**
- 검색: `search_news`·`search_blog`·`search_cafearticle`·`search_kin`·`search_image`·`search_webkr`·`search_book`·`search_encyc`·`search_local`·`search_shop`·`search_academic`.
- 데이터랩: `datalab_search`(검색어 트렌드), `datalab_shopping_*`(카테고리/키워드/기기/성별/연령별 쇼핑 트렌드).
- 기타: `get_current_korean_time`, `find_category`.

**6. AptInfo** — `get_region_code`, `get_apt_list`, `get_apt_info`(+`_bulk`), `get_apt_price`(실거래가).

**7. UsStockInfo** — `get_stock_info`, `get_historical_stock_prices`, `get_financial_statement`, `get_finance_news`, `get_holder_info`, `get_recommendations`, `get_stock_actions`, `get_option_expiration_dates`/`get_option_chain`.

**8. YouTubeData** — `search_videos`/`search_live_videos`/`search_playlists`, `get_video_details`/`get_video_comments`, `get_transcripts`/`list_available_captions`(자막), `get_related_videos`/`get_trending_videos`, `get_channel_details`/`_statistics`/`_top_videos`, `get_playlist_details`/`_items`, `get_video_categories`.

## 활용 아이디어 ([[내-프로필]] 관점)
- **일정·알림 자동화**: KakaotalkCal `CreateEvent` + KakaotalkChat `MemoChat`로 "정리 결과·리마인드"를 카카오로 푸시 → [[schedule-reporter-kakao]] 패턴을 코드 없이.
- **동향 추적**: NaverSearch `search_news`/`datalab_search` + YouTubeData `get_transcripts`로 AI 업계 뉴스·영상 요약 파이프라인 → [[Claude-Code-업데이트-동향]] 갱신 자동화.
- **TodoMate**로 위키 작성 후보·action item 관리.

## 🆕 🔥 (2026-09-17) 카카오가 **서드파티 에이전트의 배포 채널**이 됐다
> 🧠 이 절은 [[AI-주간-소식-2026-W38]] 8차 감사에서 온 업계 관측이다. 위 §활용 아이디어가 *"카카오를 내 자동화의 푸시 채널로 쓴다"* 였다면, 이 절은 **방향이 반대** — 카카오가 남의 에이전트를 실어 나르는 플랫폼이 되는 쪽이다.

- 📄 **(KR-W38-99) 플랫폼 쪽** — 카카오+LGU+ '모두의 AI': *"카카오톡과 전화로 접속하는 국민 AI 챗봇. 베타는 기본 챗봇이지만 **신청·예약·결제 등 실제 업무를 처리하는 완결형 에이전트**로 확장. **멀티 모델 라우팅**(K-엑사원·카나나·외부 모델) 적용, **10월 베타**."*
- 📄 **(KR-W38-101) 입점 쪽** — LF몰: *"카카오톡에 탑재된 AI 에이전트 서비스 **'Kakao Tools(카카오 툴즈)'** 를 통해 AI 패션 추천 제공. **ChatGPT for Kakao 연동** 방식."*([팝콘뉴스](http://www.popcornnews.net/news/articleView.html?idxno=133225))
- 🔥 🧠 **두 기사를 같이 봐야 의미가 산다**: (99)는 *만들겠다는 발표*고 (101)은 **이미 외부 브랜드가 올라타 서비스 중**이라는 실사례다 — 한쪽만 보면 *"아직 발표 단계"* 로 오독된다.
- ✅ **[[내-프로필]] 관점 함의**: 🧠 [[schedule-reporter-kakao]]·[[mailer|CS SmartHub]] 계열 도구의 **배포 형태 후보**가 하나 늘었다. 📄 (KR-W38-62) 핌즈가 *"별도 앱이 아니라 이미 쓰는 메신저 안에 넣었다"* 고 한 선택의 **플랫폼 판본**이다.
- ⚠ 🚨 📄 입점 조건·수수료·API 사양은 raw에 **없음**. *"ChatGPT for Kakao 연동"* 이 OpenAI 경유라는 뜻인지, 그렇다면 (99)의 *자체 멀티 모델 라우팅*과 어떻게 공존하는지는 **불명** — 확인 전 단정하지 않는다.
- 🧠 (KR-W38-38) 위챗 '샤오웨이'(WeLM 기반 생활 업무 자동화)가 이 방향의 **중국 선행 사례**다.

## 🆕 (2026-10-23) 예고됐던 「10월 베타」가 시연으로 왔다 — Kanana Space 'Ryan'
> 🧠 이 절은 [[AI-주간-소식-2026-W43]] W43-40·41(10차 감사 실반영)에서 온 업계 관측이다. 위 §2026-09-17 절의 *"10월 베타"* 예고가 실제로 지켜졌는지 확인하는 후속.

- 📄 **(W43-40)** KED Global(10/13): *"카카오가 **Kanana Space** AI 에이전트 서비스 베타 공개. KakaoTalk 안에서 **화면 스와이프로 에이전트(Ryan) 호출** → 일정 관리·답장 초안 작성·쇼핑 주문·결제까지 통합 처리 시연."*
- 📄 **(W43-41)** Guru.today(10/01): *"SK텔레콤·카카오·KT가 미국 플랫폼 대안으로 자체 AI 에이전트 서비스를 **10월 중 무료** 출시 예정 — **대리 전화**(에이전트가 매장·관공서에 대신 전화) 포함."*
- 🧠 **계보**: [[AI-주간-소식-2026-W32]] *전 국민 AI 에이전트* 선언(8/06) → 위 (KR-W38-99) *모두의 AI, 10월 베타* 예고 → [[AI-주간-소식-2026-W41]] W41-39 *Kanana-2.6* MoE → 이번 **제품 시연**. 위 §활용 아이디어의 *KakaotalkCal·Chat* 이 MCP 도구로 열어 둔 동작(일정·메시지)을 **카카오가 자기 에이전트로 직접** 하기 시작한 것.
- ✅ 🧠 [[내-프로필]] 관점: [[schedule-reporter-kakao]]처럼 *카카오로 결과를 푸시하는* 개인 자동화는 플랫폼 에이전트와 **같은 칸(일정·알림)** 에 놓이게 됐다 — 차별점은 *내 데이터 소스(사내 일정·메일)를 붙인다* 는 쪽에 있다. 📄 서드파티 에이전트가 Ryan에 붙을 수 있는지(API·입점 경로)는 raw에 **없음** → 확인 전 배포 경로로 가정하지 않는다.
- ⚠ 📄 *모두의 AI* 와 *Kanana Space* 가 같은 서비스인지, 정식 출시일·결제 연동 범위는 raw에 **없음**. W43-41은 10/01 **예고** 기사.
- 🆕 📄 **(2026-11-13 보강) 정식 출시일 빈칸이 채워졌다** — [[AI-주간-소식-2026-W46]] W46-55(ZDNet 10/14, `raw/ai-digest/naver-2026-11-13.md`): *"카카오가 '모두의 AI' 서비스를 **12월 정식 출시** 계획. 개인형 AI 에이전트를 단계적으로 도입할 예정."* 🧠 같은 시기 네이버도 *연내 개인형 에이전트 앱*(W46-46)을 내놓고, *"결제·예약 확정은 이용자가 직접"*(W46-47)이라는 원칙을 밝혔다. 카카오 에이전트가 결제를 대신 처리하는 범위도 이 기준과 비교해서 봐야 한다. ⚠ 서드파티 입점 경로·결제 연동 범위는 여전히 raw에 **없음** → 12월 출시 때 다시 확인.
- 🆕 📄 **(2026-11-29 보강) 모델 층: 카나나 오픈소스 공개 기사**: [[AI-주간-소식-2026-W48]] W48-49(dpg.danawa, `raw/ai-digest/naver-2026-11-29.md`)에 *"카카오가 차세대 오픈소스 LLM 'Kanana-2' 공개"* 가 실렸다. 🧠 (KR-W38-99) *모두의 AI* 가 라우팅하는 모델 중 하나(카나나)를 바깥에서도 받아 쓸 수 있게 된다는 뜻이다. 카카오 서비스에 입점하지 않고도 같은 모델로 한국어 기능을 시험해 볼 수 있다. ⚠ 10월에 이미 *Kanana-2.6*(W41-39)이 발표됐으므로 이 기사가 새 공개인지, 예전 기사를 옮긴 것인지는 raw로 **불명**이다. 라이선스·공개 경로도 raw에 **없음**.

## 의외의 연결점
- **카카오 푸시 = 알림 전략**: 개인 KakaotalkChat/Cal로 "결과를 사람에게 푸시" → [[에이전트-자동화-도구]]의 "자동화의 마지막 단계 = 알림".
- **NaverSearch 연령·성별 데이터랩**: 타게팅·트렌드 분석에 활용할 수 있는 데이터 소스.

## 관련 문서
- [[내-MCP-커넥터-환경]] · [[schedule-reporter-kakao]] · [[에이전트-자동화-도구]] · [[Claude-Code-업데이트-동향]] · [[내-프로필]]
- 🆕 [[AI-주간-소식-2026-W48]] — W48-49 Kanana-2 오픈소스 공개 기사(⚠ W41-39 Kanana-2.6보다 뒤에 나왔는데 "차세대"라고 부름, 확인 필요)
- 🆕 [[AI-주간-소식-2026-W46]] — W46-55 카카오 '모두의 AI' 12월 정식 출시 · W46-46·47 네이버 개인형 에이전트와 "확정은 사람" 원칙(비교 기준)
- 🆕 [[AI-주간-소식-2026-W38]] — (KR-W38-99) 카카오+LGU+ '모두의 AI' 플랫폼 · (KR-W38-101) LF몰 Kakao Tools 첫 입점 · (KR-W38-38) 위챗 샤오웨이(중국 선행 사례) · 🆕 [[mailer|CS SmartHub]](배포 형태 후보)
- 🆕 [[AI-주간-소식-2026-W43]] — W43-40 Kanana Space 'Ryan' 베타 · W43-41 통신 3사 무료 에이전트 (§2026-10-23) · [[AI-주간-소식-2026-W32]] *전 국민 AI 에이전트* 선언 · [[AI-주간-소식-2026-W41]] W41-39 Kanana-2.6
- 🆕 [[AI-주간-소식-2026-W50]] — 카나나 멀티모달(텍스트·이미지·음성) 공개(12/01) · W50-16 줌 K-EXAONE 검색 상용화: 라우팅 대상 국내 모델 두 개가 각각 제품으로 나온 사례. ⚠ 카나나 스페이스와 같은 제품인지 불명 (12/08 재대조)
