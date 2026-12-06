# 1분 링크 · 1+1 도구

**1분 링크(@1min_link)** 채널의 영상에서 소개한 무료 도구를 모아두는 곳입니다.
설치도 회원가입도 없이 링크만 열면 바로 쓸 수 있고, 입력한 값은 서버로 전송되지 않습니다.

- 공개 주소: <https://1minlink-kr.github.io/1min-link/>

## 공개 중인 도구

| 편 | 도구 | 주소 | 소스 |
|---|---|---|---|
| EP.02 | 내 놓친 지원금 10초 체크 (혜택알리미 + 12월 31일 마감) | [`/ep02/`](https://1minlink-kr.github.io/1min-link/ep02/) | `ep02/index.html` |
| EP.01 | 실손 빼고 내 실제 의료비 공제액 10초 계산기 | [`/ep01/`](https://1minlink-kr.github.io/1min-link/ep01/) | `ep01/index.html` |
| 글로벌 | Freelance Invoice & Net Payout Calculator (영문, 5개 통화) | [`/global-invoice/`](https://1minlink-kr.github.io/1min-link/global-invoice/) | `global-invoice/index.html` |

## 구조

```
index.html    # 채널 랜딩 (도구 목록 · 네이비+골드)
ep01/index.html  # EP.01 실손 의료비 계산기 (단일 HTML, 오프라인 동작)
ep02/index.html  # EP.02 지원금 체크리스트 (단일 HTML, 오프라인 동작)
ep03/index.html  # EP.03 숨은 돈 4곳 체크 (단일 HTML, 오프라인 동작)
global-invoice/index.html     # 글로벌 프리랜서 인보이스·순수익 계산기 (영문, 외부 요청 0)
global-invoice/preview_*.png  # 데스크톱·모바일 검수 스크린샷
```

## 새 도구 추가하기

1. `epNN/index.html` 로 단일 HTML 파일을 넣습니다(외부 CDN 없이 자체 완결 권장).
2. 루트 `index.html`의 도구 카드 목록에 한 줄 추가합니다.
3. `main` 브랜치에 푸시하면 GitHub Pages가 1~2분 안에 반영합니다.

## 고지

도구는 일반적인 정보를 바탕으로 만든 참고용이며, 세무·법률 대리나 자문이 아닙니다.
