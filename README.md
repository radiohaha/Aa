# 알뜰 비교 노트 (Aa)

생활비·카드·쇼핑 적립률을 직접 확인한 숫자와 조건으로 정리하는 정적 블로그입니다.
GitHub Pages로 `https://radiohaha.github.io/Aa/` 에서 서비스됩니다.

## 구조

```
.
├── index.html          # 홈 (최신 글 목록)
├── style.css           # 공통 스타일 (라이트/다크 자동, 모바일 우선)
├── posts.json          # 발행 글 인덱스 (자동화 스크립트가 읽고 쓰는 파일)
├── images/             # 글·카드 썸네일·OG용 이미지 (1200px 이하 최적화 JPEG)
├── posts/
│   └── YYYY-MM-DD-slug.html
├── rss.xml             # RSS 2.0 피드
├── sitemap.xml         # 사이트맵
├── robots.txt          # 크롤링 규칙 + 사이트맵 위치
└── .nojekyll           # GitHub Pages에서 Jekyll 처리 비활성화
```

## 톤 원칙: 사람이 쓴 잡지 칼럼처럼

이 블로그는 안내문이 아니라 **재치 있는 관찰자**가 커피 한 잔 놓고 진짜 이야기를 해 주는 톤으로 씁니다.

- **말투**: `~습니다 / ~죠 / ~거든요 / ~해요 / ~더라고요`를 자연스럽게 섞습니다. `~총정리`, `알아보겠습니다`, `결론적으로`, 기계적인 불릿 나열, `·`나 `—`로 이어 붙이는 문장은 쓰지 않습니다.
- **리듬**: 긴 문장 뒤에 짧은 한 줄을 툭 던져 웃음 포인트를 만듭니다. 예: "솔직히 말할게요.", "근데 진짜 웃긴 건 뭔지 아세요?", "한 줄로 요약하면 이거죠."
- **비유**: 건조한 숫자와 조건을 생활 속 장면에 빗댑니다. 예: 룰렛 `꽝`은 가챠 함정, 자급제 혼입 제외는 지뢰, `KB Pay 60일 뒤 지급`은 받은 줄도 까먹는 돈, `페이북 2.5% 확정`은 재미없지만 제일 일 잘하는 동료.
- **소제목**: `1. 비교` 같은 건조한 제목 대신 `Part 1. 공짜라더니, 룰렛이랑 자급제 지뢰밭`, `결론. 그래서 저는 뭐 쓰냐고요?`처럼 읽고 싶게 씁니다. 검색에 걸려야 하는 핵심 단어는 제목과 첫 문단에 그대로 남깁니다.
- **숫자는 그대로**: 비유를 얹어도 적립률·한도·기간·조건은 100% 원문 그대로 적고, 표는 읽기 쉽게 깔끔하게 유지합니다. 확인한 사실과 추측을 섞지 않습니다.
- **금지**: 사용자의 실명·주소·연락처·계좌·카드·경험담 같은 개인 정보를 사이트 어디에도 넣지 않습니다. 확인하지 않은 통계나 후기를 지어내지 않습니다.

## 이미지 규칙

- 글 본문에는 2~3장의 **깔끔한 편집 화보풍 이미지**(자연광, 미니멀한 책상·소품, 사람 얼굴 없음)를 `<figure class="post-figure">`로 넣습니다. 이미지 안에 글자·로고·워터마크는 넣지 않습니다.
- 생성 원본은 PNG로 받아 `PIL`로 가로 1200px 이하 JPEG(quality 82, progressive)로 변환해 `images/`에 저장합니다. 파일당 100~150KB 정도를 유지합니다.
- 파일 이름은 `이미지-주제-역할.jpg` (예: `coupang-cashback-hero.jpg`, `cashback-tracking-tips.jpg`, `coupang-cashback-og.jpg`).
- 첫 이미지는 홈 카드 썸네일(`index.html`의 `.post-card-thumb`)로도 쓰고, SNS 공유용 1200x630 크롭(`-og.jpg`)을 `og:image` / `twitter:image`에 연결합니다. 본문 `<img>`에는 `alt`, `width`, `height`, 첫 이미지는 `fetchpriority="high"`, 나머지는 `loading="lazy"`를 답니다.
- JSON-LD의 `image`에도 이미지 URL을 넣고, `posts.json`에는 `image` 필드(사이트 기준 상대 경로)를 기록합니다.

## 새 글 추가하는 법

1. `posts/YYYY-MM-DD-slug.html` 파일을 만듭니다. 기존 글
   (`posts/2027-01-02-coupang-cashback.html`)을 복사해 다음을 바꿉니다.
   - `<title>`, `<meta name="description">`, `canonical`, Open Graph/Twitter 메타 (`og:image` 포함)
   - JSON-LD의 `headline`, `image`, `datePublished`, `dateModified`, `mainEntityOfPage`
   - `<article>` 안의 제목·날짜·본문, `<figure>` 사진과 캡션, 하단 태그
   - 기준일이 있는 글은 본문 상단에 기준일을 명시
2. `posts.json`의 `posts` 배열 맨 앞에 새 글 항목을 추가합니다.
   (`slug`, `title`, `date`, `published_at`, `as_of`, `category`, `summary`, `image`, `path`, `url`, `keywords`)
3. `index.html`의 글 목록(`ul.post-list`) 맨 위에 같은 형식의 카드(`li.post-card`)를 추가하고
   (썸네일은 `.post-card-thumb`, 나머지 내용은 `.post-card-body`), 히어로의 글 수와 최신 업데이트 날짜를 갱신합니다.
4. `sitemap.xml`에 새 글 URL을 추가하고, `rss.xml`에 `<item>`을 추가한 뒤
   `lastBuildDate`를 갱신합니다. 이미지 enclosure의 `length`는 실제 파일 바이트 수를 적습니다.
5. 변경 사항을 `main` 브랜치에 커밋·푸시하면 GitHub Pages에 자동 반영됩니다(보통 30~60초).

## 원칙

- 모든 정보는 작성 시점에 확인한 조건과 기준일을 함께 적습니다.
- 제휴 링크·광고는 실제로 확보한 것만 넣고, 해당 글에 제휴·광고 사실을 명시합니다. 현재는 제휴 링크·광고가 없습니다.
- 개인정보(실명·주소·연락처·이메일 등)는 사이트 어디에도 넣지 않습니다.
