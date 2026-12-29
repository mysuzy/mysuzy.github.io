# Keira's Deep Notes

`https://mysuzy.github.io` — Jekyll + GitHub Pages로 운영되는 개인 블로그.

## 구조

- `_config.yml` — 사이트 제목, 설명, 주소, 플러그인 설정
- `_data/categories.yml` — 카테고리 3개(`nyt`, `toefl`, `notes`)의 이름·설명
- `_layouts/`, `_includes/` — 공통 레이아웃(홈·카테고리·포스트·페이지)
- `assets/css/style.css` — 전체 스타일 (외부 테마 의존성 없음)
- `_posts/` — 글 목록. 파일 이름은 `YYYY-MM-DD-slug.md`
- `category/` — 카테고리별 목록 페이지
- `_includes/head.html` — 검색엔진(Google Search Console, Naver Search Advisor)과 AdSense 인증 메타태그를 넣을 주석 자리

## 새 글 쓰기

`_posts/`에 `2026-12-30-제목-slug.md` 파일을 만들고 front matter를 채웁니다.

```yaml
---
layout: post
title: "글 제목"
categories: [nyt]        # nyt | toefl | notes
description: "한 줄 요약"
excerpt: "목록 카드에 보일 짧은 요약"
tags: [NYT, AI반도체]
---
본문...
```

## 검색엔진 등록 메모

1. Google Search Console / Naver Search Advisor에서 사이트(`https://mysuzy.github.io`)를 추가하고 HTML 메타태그 인증 코드를 `_includes/head.html`의 주석 자리에 넣기
2. `https://mysuzy.github.io/sitemap.xml`, `https://mysuzy.github.io/robots.txt` 자동 생성 확인
3. 사이트맵 제출
