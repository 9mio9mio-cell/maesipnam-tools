# 매십남 툴 (maesipnam-tools)

블로그 `매십남(blog.naver.com/runningajae)`에서 링크하는 무료 계산기·운세 웹 툴 모음입니다.
빌드 과정 없이 정적 파일을 그대로 올려 GitHub Pages로 서비스합니다.

## 구성

| 경로 | 내용 |
|---|---|
| `/` (index.html) | 2027 정미년 신년운세 툴 (루트에서 바로 열림) |
| `/fortune-2027/` | 같은 툴의 고정 주소. 블로그 링크는 이 주소를 씁니다 |
| `/og.png` | 카카오톡·블로그 링크 카드용 미리보기 이미지 (1200×630) |

## 툴 추가하기

1. 새 폴더를 만들고 `index.html` 한 파일로 툴을 넣습니다 (외부 CDN 없이 단일 파일 유지).
2. `og.png`를 툴에 맞게 하나 더 두고 `<meta property="og:image">`를 절대 주소로 적습니다.
3. 툴이 2개 이상이 되면 루트 `index.html`을 목록 페이지로 바꾸고, 각 툴은 `/<name>/`으로 엽니다.

## Pages 설정

Settings → Pages → Source: Deploy from a branch → Branch `main`, 폴더 `/ (root)`.
