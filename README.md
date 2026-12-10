# tae-reels

@tae.check 릴스 예약 발행 (dr-kevin-instagram 과 같은 방식, 대기열·기록은 완전히 따로).

- 대기열: `queue_reels.txt` (위에서부터), 게시물: `posts/<폴더>/` (video.mp4 · cover.jpg · post.json)
- `post.json` 의 `publish_at` 이 지난 편만 예약 실행(10분 간격)이 발행. `publish_at` 이 없으면 Run workflow 로만.
- Secrets: `IG_USER_ID`(17841433372164841) · `IG_ACCESS_TOKEN` · (선택) `GH_PAT_SECRETS` — 토큰 자동 교체용
- 저장소는 public 유지 (인스타가 raw URL 에서 영상을 가져감)
