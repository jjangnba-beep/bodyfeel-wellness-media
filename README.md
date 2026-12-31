# bodyfeel-wellness-media (공개 미디어 호스팅)

바디필(@bodyfeel_spinning) 웰니스 카드뉴스 v2.2 자동 파이프라인의 **공개 미디어 전용** 저장소입니다.
Meta Graph API(Instagram Graph API · Threads API)는 공개 HTTPS URL 의 이미지/영상만 내려받기 때문에
비공개 코드 저장소(`jjangnba-beep/bodyfeel-wellness-auto`)의 GitHub Actions 워크플로가 이 저장소의 `main` 브랜치로 미디어만 밀어 넣습니다.

- GitHub Pages 공개 주소: https://jjangnba-beep.github.io/bodyfeel-wellness-media/
- 경로 규칙
  - 카드뉴스: `wellness/issue-<이슈번호>/01.jpg ~ 07.jpg` (1080×1440, v2.2 7장)
  - 릴스(선택): `wellness/reels-<이슈번호>/reels.mp4` · `cover.jpg`
- 이 저장소에는 **코드·토큰·설정·개인정보가 전혀 없습니다** (공개 이미지/영상과 이 안내뿐).
- 발행 계정: Instagram `@bodyfeel_spinning` · Threads `@bodyfeel_spinning`
- 광고 슬롯(06장): ISBDA · 국제스텝박스댄스협회 `@isbda_official` (`광고 · AD` 표시)

`index.html` 은 저장소 소개용 정적 페이지입니다. 미디어 파일은 워크플로만 추가합니다.
