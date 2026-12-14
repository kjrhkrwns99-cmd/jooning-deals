# 주닝픽 오늘의 핫딜

쿠팡 파트너스 실제 특가 상품을 모아 보여주는 **모바일 퍼스트 특가 큐레이션 웹사이트**입니다.
스레드·카카오톡 오픈채팅방 유입용으로 만들었고, GitHub Pages로 무료 배포됩니다.

- 사이트: https://kjrhkrwns99-cmd.github.io/jooning-deals/
- 파트너스 ID: `AF4838174`
- 모든 상품 링크: `https://link.coupang.com/a/...` (곽준 님 계정으로 발급한 실제 단축 링크)

## 구조

| 파일 | 역할 |
|---|---|
| `index.html` | 화면 전체 (HTML + CSS + JS, 단일 파일) |
| `deals.json` | **데이터만** 담당 — 매일 이 파일만 갱신하면 사이트가 자동으로 바뀝니다 |

### deals.json 형식

```json
{
  "brand": "주닝픽 오늘의 핫딜",
  "tagline": "한 줄 소개",
  "updatedAt": "2026-12-15T00:45:00+09:00",
  "partnerId": "AF4838174",
  "kakaoOpenChatUrl": "",
  "notice": "이 포스팅은 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다.",
  "categories": ["전체", "가전·IT", "주방·생활", "생필품"],
  "deals": [
    {
      "id": "쿠팡 상품ID",
      "category": "가전·IT",
      "title": "상품명",
      "image": "https://...coupangcdn.com/...",
      "originPrice": 23000,
      "salePrice": 6900,
      "discountRate": 70,
      "url": "https://link.coupang.com/a/XXXX",
      "hook": "한 줄 카피 (선택)"
    }
  ]
}
```

- `kakaoOpenChatUrl`에 오픈채팅방 링크를 넣으면 상단에 카톡 배너가 **자동으로 나타납니다.** 비어 있으면 배너는 숨겨집니다.
- `updatedAt`은 상단 배지에 `12/15 오전 12:45 업데이트` 형태로 표시됩니다.
- `category`는 `categories`에 있는 값 중 하나를 쓰면 탭 개수/필터가 자동으로 맞춰집니다.

## 매일 업데이트하는 법

1. 쿠팡 파트너스 → 링크 생성 → 상품 링크에서 상품을 고릅니다.
2. `링크 생성` → 나온 단축 URL과 상품명·정가·할인가·할인율·이미지를 확인합니다.
3. `deals.json`을 새 내용으로 교체하고 `updatedAt`을 바꿉니다.
4. 커밋·푸시하면 1~2분 뒤 사이트에 반영됩니다.

> 이미지 URL은 `...thumbnails/remote/492x492ex/...` 형태가 카드에 가장 선명합니다.
> 이미지가 깨져도 카드에 기본 이미지가 자동으로 들어갑니다.

## 고지

이 사이트의 모든 상품 링크는 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다.
가격·재고·할인율은 쿠팡 사정에 따라 실시간으로 바뀔 수 있습니다.

## 모바일 미리보기

PC에서 폰 화면으로 보고 싶으면 `https://kjrhkrwns99-cmd.github.io/jooning-deals/preview-mobile.html` 을 열면 됩니다(390×844 프레임). 실제 배포 페이지는 `index.html` 하나뿐이고, 미리보기 페이지는 확인용입니다.
