# 텅장 서바이벌 — 월급날까지 7일

[![첫선 Verified Debut](https://cheotseon.com/expo/verified/entry-my6ux1p3-jalem.svg)](https://cheotseon.com/expo/cert/CS-R1-E1353) [![Playable on PIKWARP](https://pikwarp.com/badge/tongjang-survival.svg)](https://pikwarp.com/g/tongjang-survival?utm_source=badge&utm_medium=embed)

월급날까지 7일, 통장에 30만 원. 아침·저녁으로 찾아오는 14장의 유혹 카드를 2택1로 버티는 3분 웹 게임입니다.

- **플레이:** https://yongj7.github.io/tongjang-survival/
- **만든 목적:** 첫선 — 제1회 AI 창작·메이커 등단전 출품작 (분야: 게임 · 유형: AI 서비스)
- **제작자:** 성용제

## 게임 규칙

1. 통장 잔고 300,000원으로 시작합니다.
2. 하루에 두 번(아침·저녁), 7일 동안 총 14장의 유혹 카드가 찾아옵니다.
3. 카드마다 2가지 선택지 중 하나를 고르면 잔고가 줄거나 지켜집니다. (금액은 고른 뒤 공개)
4. 7일이 끝나거나 잔고가 0원이 되면 최종 잔고 · 이번 주에 참은 것 목록 · 5단계 등급이 나옵니다.
5. 등급: 철벽 통장 마스터 🏆 · 알뜰 방어 성공 💪 · 아슬아슬 생존 😅 · 위태로운 월말 🥲 · 텅장 직행 💸
6. 마음이 바뀌면 고른 직후 「↩ 바꾸기」로 되돌려 다시 고를 수 있습니다.

## 특징

- **오늘의 카드:** 한국 시간(KST) 날짜를 시드로 카드 조합·순서·선택지 순서가 매일 자정에 바뀝니다. (같은 날은 누구나 같은 카드)
- **무로그인 · 무의존성:** HTML/CSS/JS 단일 파일, 외부 API·광고·추적 없음. 기록은 브라우저 `localStorage`에만 저장됩니다.
- **공유:** 결과 한 줄 복사, 결과 이미지(PNG) 저장, 결과 텍스트 공유.
- **접근성:** 키보드(1/2 선택), 스크린리더용 잔고 알림, 동작 줄이기(prefers-reduced-motion) 지원.

## 파일

- `index.html` — 게임 전체 (스타일·카드 데이터·로직 포함)
- `og-image.png` — 대표 이미지 / OG 이미지 (1200×630)

## AI 활용

- 사용한 AI: Claude
- AI 활용 단계: AI 제작 (C단계 · 주저자) — 코드·문구 초안을 AI가 작성하고, 소재·시나리오 방향·유혹 카드·가격·등급 기준·최종 검수는 제작자가 직접 했습니다.
